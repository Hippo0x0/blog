# NSThread+Runloop原理

## 入口方法返回，线程就结束了

假设我们要在一条 JS 线程上先加载脚本，等用户点击按钮后，再调用脚本里的函数。先让线程跑起来。

```objc
NSThread *thread = [[NSThread alloc] initWithBlock:^{
    @autoreleasepool {
        loadScript();
    }
}];
[thread start];
```

脚本加载完，入口 Block 就返回了，线程也随之结束。即使还持有这个 NSThread 对象，用户点击按钮时，也没法再让原来的线程执行回调。要让它接着处理第二个、第三个任务，入口方法就得留在循环里。

## 在线程里加一个 do-while

先用伪代码写一个只处理任务的循环。

```c
do {
    if (hasWork()) {
        processWork();
    }
} while (!shouldStop());
```

这样线程能一直活着。可如果用户过了十秒才点击按钮，这十秒里它会一直检查有没有工作，白白占用 CPU。

## 没有任务就睡眠，有消息再唤醒

把上面的反复检查换成一次阻塞等待。假设通知可以排队，先到的消息会留给下一次接收。

```c
do {
    waitForMessage();
    if (shouldStop()) break;
    processWork();
} while (true);
```

在 Apple 公开的 [Core Foundation 实现](https://github.com/apple-oss-distributions/CF/blob/main/CFRunLoop.c#L2288) 中，RunLoop 空闲时会等待一组 Mach 端口，其中一个是它自己的唤醒端口 `_wakeUpPort`。其他线程调用 [CFRunLoopWakeUp](https://github.com/apple-oss-distributions/CF/blob/main/CFRunLoop.c#L2529) 时，系统会在需要时向这个端口发一条很小的 Mach 消息。

以 React Native 的 JS 线程为例，沿着 `waitForMessage()` 对应的调用路径往下看，就能看到 RunLoop 在哪里进入内核。图中省略了部分包装函数，底部四个分支列出 XNU 的 [ipc_mqueue.c](https://github.com/apple-oss-distributions/xnu/blob/main/osfmk/ipc/ipc_mqueue.c) 在不同情况下处理的工作。

```text
RN JS Thread
    │
    ▼
CFRunLoopRunInMode
    │
    ▼
__CFRunLoopRun
    │
    ▼
__CFRunLoopServiceMachPort
    │
    ▼
mach_msg
════════════════════════════ 用户态 / 内核态
    │
    ▼
Mach IPC
    │
    ▼
ipc_mqueue.c
    │
    ├── 接收消息
    ├── 等待消息
    ├── 释放消息队列容量
    └── 唤醒等待线程
```

如果消息先到，JS 线程调用 `mach_msg()` 时就能直接取走排队的消息。消息出队后腾出的空间可以让因队列已满而等待的发送线程继续发送。

如果 JS 线程先到，暂时没有消息可取，它就会在接收操作中阻塞。内核把它置于等待状态，CPU 可以转去执行其他线程。整个过程无需定时中断来反复检查有没有新任务。

线程让出 CPU 时，`runRunLoop`、`CFRunLoopRunInMode()` 和 `__CFRunLoopRun()` 都还没返回，它们的调用帧依然留在这条线程的用户栈上。内核还会保存恢复执行所需的寄存器状态，包括栈指针和程序计数器。切换线程时，无需把整条用户栈复制一遍。

Mach 消息到达后，内核让等待中的 JS 线程重新具备运行条件，调度器决定它何时在哪个 CPU 核上继续执行。等这条线程再次获得 CPU，系统恢复执行上下文，`mach_msg()` 返回，程序就沿着原来的调用栈回到内层循环，继续处理任务。可以从 XNU 的 [ipc_mqueue_post](https://github.com/apple-oss-distributions/xnu/blob/main/osfmk/ipc/ipc_mqueue.c#L590) 看消息如何交给接收者。

## 把任务放进 RunLoop 的 Block 列表

现在主线程能叫醒 JS 线程了。用户点了哪个按钮、该调用哪个 JS 函数，这些信息怎么传过去？

可以给 RunLoop 加一个待执行的 Block 列表。主线程把要做的事封装成 Block，先追加到列表，再发唤醒通知。JS 线程醒来后，取出一批 Block，释放列表锁，再逐个执行。这样即使某个 JS 函数跑得很久，主线程也能继续投递任务。

假设 JS 线程已经把自己的 RunLoop 引用保存为 `jsRunLoop`，主线程就可以通过这个引用提交任务。

```objc
CFRunLoopPerformBlock(jsRunLoop, kCFRunLoopCommonModes, ^{
    @autoreleasepool {
        task();
    }
});
CFRunLoopWakeUp(jsRunLoop);
```

假设此时 JS 线程正在休眠，主线程提交一个任务，过程如下。

```text
主线程                                  JS 线程
  │                                       │
  │                              __CFRunLoopRun()
  │                                       │
  │                              mach_msg() 阻塞
  │                                       │
  ├─ CFRunLoopPerformBlock()              │
  │    └─ 加锁，追加到 Block 链表         │
  │                                       │
  ├─ CFRunLoopWakeUp()                    │
  │    └─ 发送 Mach 消息 ────────────────→ 唤醒
  │                                       │
  │                              __CFRunLoopDoBlocks()
  │                                  └─ 执行 JS
  │                                       │
  │                              mach_msg() 再次阻塞
```

图里的 `CFRunLoopPerformBlock` 会加锁，把 Block 追加到目标 RunLoop 的链表末尾，再解锁。Block 留在进程内存里，Mach 消息只负责唤醒。JS 线程恢复执行后，`__CFRunLoopDoBlocks` 取出可以执行的 Block，调用完再回到循环。

这也解释了为什么连续提交三个 Block，不一定要让线程睡下再醒来三次。唤醒通知可以合并，待执行列表里仍然有三个任务。如果线程正在执行一段很长的 JS，新提交的 Block 也得等 RunLoop 再次有机会处理它。

把三次采样的调用栈并排看，省略中间的包装函数，就很直观了。

```text
第一次休眠              执行任务                 再次休眠
runRunLoop             runRunLoop              runRunLoop
  CFRunLoopRunInMode     CFRunLoopRunInMode      CFRunLoopRunInMode
    __CFRunLoopRun         __CFRunLoopRun          __CFRunLoopRun
      mach_msg               __CFRunLoopDoBlocks     mach_msg
                               block
                                 evaluateJavaScript
```

上图是示意。第一次等待返回后，线程调用 Block。任务结束，JS 调用和 Block 的栈帧依次弹出，RunLoop 再次调用消息接收函数。下一次任务可以复用这块栈空间，任务数量不会累积成调用栈深度。

到这里，一个能在固定线程上接收任务、空闲时休眠、收到通知后继续执行的 RunLoop 就搭好了。只要所有任务都按同一套规则处理，这个模型就够用了。

## Mode 决定这一轮处理哪些事件

同一个 RunLoop 可以有多个 Mode。每个 Mode 都可以注册输入源（Source）、定时器（Timer）和观察者（Observer）。图中用 A、B 区分两组注册项，同一项也可以注册到多个 Mode。

```text
RunLoop
 ├── DefaultMode
 │    ├── Source A
 │    ├── Timer A
 │    └── Observer A
 │
 └── TrackingMode
      ├── Source B
      ├── Timer B
      └── Observer B
```

假设同一条线程既要处理手指拖动，又要定时刷新一份列表。拖动期间，我们希望继续处理触摸事件，把列表刷新推迟到拖动结束。可以给事件标上适用的运行模式，每次进入 RunLoop 时选一个模式，只处理这个模式允许的工作。

iOS 主线程在跟踪触摸时可以进入 `UITrackingRunLoopMode`。只注册在 `NSDefaultRunLoopMode` 的定时器就得等默认模式再次运行，才有机会触发。

回头看上面的投递代码，`CFRunLoopPerformBlock` 的第二个参数是 `kCFRunLoopCommonModes`。它代表一组模式，默认模式也在其中。JS 线程运行在 `kCFRunLoopDefaultMode` 下，所以能取到这个 Block。即使唤醒成功，模式不匹配的 Block 也会留在列表里等下一次机会。

## Source0 和空闲时的退出条件

前面的简化模型约定，任务列表空了就等。Core Foundation 还会判断当前 Mode 能否继续运行。在上面的 JS 线程上，如果没有输入源、定时器，也没有匹配这个 Mode 的待执行 Block，RunLoop 就可能直接返回 `kCFRunLoopRunFinished`。这个空档在启动时就可能出现，也可能出现在刚执行完最后一个 Block 时。

Source0 是一种由应用主动标记的输入源。通常，提交方用 `CFRunLoopSourceSignal` 标记它有工作，再用 `CFRunLoopWakeUp` 唤醒线程。RunLoop 处理这个 Source0 时会调用它的 `perform` 回调。

为了让线程在空闲时也能等待，可以注册一个空 Source0。把初始化代码简化一下，就能看出它的用途。

```objc
CFRunLoopSourceContext context = {0};
CFRunLoopSourceRef source = CFRunLoopSourceCreate(NULL, 0, &context);
CFRunLoopAddSource(CFRunLoopGetCurrent(), source, kCFRunLoopDefaultMode);
CFRelease(source);
```

这个 Source0 的 `perform` 回调为空，也无需主动标记它。RunLoop 添加后会持有它，所以最后的 `CFRelease` 只释放创建者的引用。只要它还注册在默认模式里，哪怕最后一个 Block 已经执行完，默认模式仍有输入源，JS 线程就能继续等待下一次点击。

## React Native 如何用 NSThread + RunLoop 管理 JS 引擎事件

回到开头的例子。脚本加载完成十秒后，用户点了一下按钮，谁把这次点击交给 JS 引擎？下面沿着 React Native 0.76 的 iOS 新架构看一次异步投递。

### 启动 JS 线程，等待第一项任务

RN [创建 NSThread 时](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/ReactCommon/react/runtime/platform/ios/ReactCommon/RCTJSThreadManager.mm#L56)，把类方法 `+runRunLoop` 指定为线程入口。调用 `start` 后，新线程才开始执行这个方法。方法里先用 `CFRunLoopGetCurrent()` 获取当前线程关联的 RunLoop，首次获取时系统会按需创建。把前面那个空 Source0 注册为 `noSpinSource` 后，RN 调用 Core Foundation 的 C 函数 `CFRunLoopRunInMode()`，这条 JS 线程就进入了事件循环。

```text
JS 线程启动
  └─ +[RCTJSThreadManager runRunLoop]   // RN 的线程入口
       └─ CFRunLoopRunInMode()          // 外层 while 的条件里调用
            └─ CFRunLoopRunSpecific()
                 └─ __CFRunLoopRun()    // 内层 do-while
                      └─ __CFRunLoopServiceMachPort()
                           └─ mach_msg() // 空闲时进入内核等待
```

把 [RN 的线程入口](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/ReactCommon/react/runtime/platform/ios/ReactCommon/RCTJSThreadManager.mm#L81) 简化一下，可以看到外层还有一个 `while`。

```objc
while (CFRunLoopRunInMode(kCFRunLoopDefaultMode, timeout, NO)
       != kCFRunLoopRunStopped) {
    RCTAssert(NO, @"unexpected return");
}
```

翻到 Apple 公开的 [CFRunLoop.c](https://github.com/apple-oss-distributions/CF/blob/main/CFRunLoop.c#L2240)，可以看到 `__CFRunLoopRun` 自己就有一个 `do ... while`。只看一个空闲的 JS 线程收到 Block 的路径，可以简化成下面这样。

```text
进入 CFRunLoopRunInMode
  ┌→ 处理当前模式下待执行的 Block 和事件
  │  没有工作时，阻塞等待 Mach 消息
  │  收到消息，恢复执行
  │  处理事件和待执行的 Block
  └─ 继续运行，直到满足退出条件
返回退出原因
```

这里最容易忽略的是第三个参数 `NO`。它表示处理完一个输入源后继续运行。再加上 RN 传了一个非常长的超时时间，正常情况下，成千上万个 JS 任务都可以在同一次 `CFRunLoopRunInMode` 调用中完成。

外层的 `while` 只在这次调用返回时才能做比较。如果返回值是 `kCFRunLoopRunStopped`，线程入口正常结束。如果因为模式变空、超时等原因返回，就会走到那条断言。可以对照 [RCTJSThreadManager.mm](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/ReactCommon/react/runtime/platform/ios/ReactCommon/RCTJSThreadManager.mm#L81) 看。

### 加载脚本，等待用户点击

RN 启动 JS 线程后，会先[在 JS 线程上获取当前 RunLoop](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/ReactCommon/react/runtime/platform/ios/ReactCommon/RCTJSThreadManager.mm#L26)，交给 `RCTMessageThread` 保存。[RCTInstance 创建 React 实例时](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/ReactCommon/react/runtime/platform/ios/ReactCommon/RCTInstance.mm#L218)，把 JS Runtime 和这条消息线程一起交给 C++ 层的 `ReactInstance`。加载应用脚本时，RN 通过 [evaluateJavaScript](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/ReactCommon/react/runtime/ReactInstance.cpp#L206) 执行 bundle。脚本执行结束后，Runtime 仍由实例持有，JS 线程可以回到 RunLoop 休眠。

### 点击到达，唤醒线程执行回调

假设这次点击需要异步交给 JS 处理。省略原生事件分发和 React 内部的调度细节，跟着一个需要访问 Runtime 的任务往下看。

```text
原生侧收到点击
  └─ RN 调度需要在 JS 线程执行的工作
       └─ RuntimeExecutor → RCTMessageThread::runOnQueue
            └─ runAsync → CFRunLoopPerformBlock + CFRunLoopWakeUp
                              ↓
JS 线程从等待中恢复
  └─ __CFRunLoopDoBlocks
       └─ callback(jsiRuntime)
            └─ RN 处理事件，调用应用注册的点击回调
```

这里有两层回调。外层是 [RuntimeExecutor 提交的 C++ 任务](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/ReactCommon/react/runtime/ReactInstance.cpp#L59)，由 [RCTMessageThread::runAsync](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/React/CxxBridge/RCTMessageThread.mm#L34) 包进 RunLoop 的 Block。等 Block 在 JS 线程上执行，任务才取得 `jsi::Runtime&`，让 RN 能进入引擎调用内层的 JS 函数。一次调度可以处理多个事件，点击次数和线程唤醒次数未必相等。

这也解释了为什么十秒后仍能访问脚本里的变量。上一次执行脚本的调用栈早已退出，点击回调和它捕获的变量仍由同一个 Runtime 中的对象引用着。回调返回后，JS 线程继续等下一项任务。

### 实例销毁，停止接收任务

[实例失效时](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/ReactCommon/react/runtime/platform/ios/ReactCommon/RCTInstance.mm#L128)，RN 把清理工作调度到 JS 线程，释放实例持有的运行时相关引用，最后清空对线程管理器的引用。


`RCTMessageThread` 用 `CFRetain` 持有 RunLoop，保证它保存的对象引用有效。线程能一直活着，则是因为入口函数一直在运行事件循环。RN 退出时通过 [quitSynchronous](https://github.com/facebook/react-native/blob/v0.76.0/packages/react-native/React/CxxBridge/RCTMessageThread.mm#L90) 协调任务停止，再调用 `CFRunLoopStop`。这时才回到外层的 while 判断。

回到 JS Runtime 的场景，GCD 串行队列能让任务依次执行，前后两次任务却可能落在不同线程上。专用线程加 RunLoop 还保留了线程身份。比如采样器启动时记住了一个 `pthread_t`，之后一直向它发采样信号，这时就得关心下一次执行 JS 的究竟还是不是那条线程。

## 只用互斥锁和条件变量实现一个 RunLoop

回到开头那十秒钟。用户还没点按钮，工作线程怎么知道队列里什么时候会多出一个任务？

最直接的办法是加锁看一眼队列，发现为空就解锁，再来一遍。互斥锁能保证读写队列时互不干扰，可只要没人争这把锁，工作线程就会一直循环，白白占用 CPU。

如果每次发现队列为空，解锁后先睡 10 毫秒呢？假如线程刚睡下，用户就点了按钮，这个任务光是等下一次检查就可能多等近 10 毫秒。缩短休眠时间能减少延迟，代价是空闲时更频繁地唤醒线程。

换个思路。提交任务的线程知道队列什么时候有了新任务，让它在入队后通知工作线程就行。C++ 的条件变量正好提供了这套等待和通知机制。

```text
加锁 → 检查队列 → 解锁 → 立即再查       空闲时持续占用 CPU
                          ↓
                       睡 10 毫秒再查   新任务可能要等下一轮
                          ↓
                       等待条件变量     入队或请求退出时通知
```

工作线程只需要在队列为空、也没人要求退出时等待。检查这两个条件时要持有锁，等待期间又得把锁让给提交任务的线程。下面的 `wait` 把释放锁和进入等待合成一个原子操作。

下面从一个工作线程的实现中抽出任务投递和批量执行的部分，省去定时器，把检查队列和进入等待放在同一把锁下。让一条专用线程调用一次 `run()`，其他线程就可以用 `post()` 提交任务。

```cpp
#include <condition_variable>
#include <functional>
#include <mutex>
#include <queue>
#include <utility>

class TaskLoop {
    using Task = std::function<void()>;
    std::queue<Task> task_queue_;
    std::mutex mutex_;
    std::condition_variable cond_var_;
    bool stopping_ = false;

public:
    bool post(Task task) {
        {
            std::lock_guard<std::mutex> lock(mutex_);
            if (stopping_) return false;
            task_queue_.push(std::move(task));
        }
        cond_var_.notify_one();
        return true;
    }

    void run() {
        for (;;) {
            std::queue<Task> tasks;
            {
                std::unique_lock<std::mutex> lock(mutex_);
                cond_var_.wait(lock, [&] {
                    return stopping_ || !task_queue_.empty();
                });
                if (stopping_ && task_queue_.empty()) return;
                std::swap(task_queue_, tasks);
            }

            while (!tasks.empty()) {
                tasks.front()();
                tasks.pop();
            }
        }
    }

    void stop() {
        {
            std::lock_guard<std::mutex> lock(mutex_);
            stopping_ = true;
        }
        cond_var_.notify_one();
    }
};
```

这里有个容易漏掉的时序。假设工作线程正在执行任务 A，主线程投递了 B，随即调用 `notify_one()`。这时没人等在条件变量上，通知就过去了。等 A 执行完，工作线程还会睡着吗？

带谓词的 `wait` 会先在锁内检查队列。B 还在队列里，条件已经满足，工作线程直接往下走。如果队列为空，`wait` 会把释放锁和进入等待作为一个原子操作完成。醒来后它重新拿锁，再检查一次条件。这样就消除了检查完队列、还没开始等待时漏掉通知的空档。

`std::swap` 把当前这一批任务换到局部队列里，随后就释放锁。即使 A 跑了很久，主线程照样可以把 B 放进共享队列。调用 `stop()` 后，循环拒绝新任务，处理完已经接收的任务再返回。持有者等工作线程退出后，就可以销毁这个对象。

### Chromium 的 Worker 线程怎么做？

再看 Chromium 的普通 Blink Worker。[NonMainThreadImpl](https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/platform/scheduler/worker/non_main_thread_impl.cc#L171) 把 `SequenceManager` 绑定到消息泵（`MessagePump`），再启动 `base::RunLoop`。上层负责从任务队列中选择工作，默认消息泵 [MessagePumpDefault](https://github.com/chromium/chromium/blob/main/base/message_loop/message_pump_default.cc#L60) 负责决定什么时候等、等多久。

```text
工作线程                                    提交线程
delegate->DoWork()                          提交新任务
    │                                           │
    ├─ 还有立即可做的工作 → 继续执行             │
    └─ 暂时空闲 → 处理空闲任务                   ▼
                    │                       ScheduleWork()
                    ▼                           │
             event_.TimedWait(等待时长) ←── event_.Signal()
                    │
                    └─ 收到通知或到达期限 → 再次检查任务
```

比如下一个定时任务在 200 毫秒后到期，消息泵可以等到那个时刻。只过了 10 毫秒就来了一个立即任务，`Signal()` 可以提前结束等待。工作线程再次调用 `DoWork()`，处理新任务，再计算还要等多久。

回到刚才 A、B 的例子。我们的循环靠队列里还留着 B 来判断是否该睡。Chromium 的自动重置型 `WaitableEvent` 还会记住一次尚未消费的信号。即使 `Signal()` 先于 `TimedWait()`，下一次等待也能立即返回。多次通知可以合并，具体有多少任务仍由任务队列记录。

这层封装也让我们绕回了前面的 Mach 消息。Chromium 的 [POSIX 实现](https://github.com/chromium/chromium/blob/main/base/synchronization/waitable_event_posix.cc#L145) 用锁、条件变量和信号状态配合等待，[Apple 实现](https://github.com/chromium/chromium/blob/main/base/synchronization/waitable_event_apple.cc#L71) 则通过 Mach 端口收发消息。上层消息泵都可以用同一对 `TimedWait()` 和 `Signal()`。

## Android 的 Looper 怎么等消息？

在 Android 上，可以用 `HandlerThread` 启动一条带消息循环的线程，再把 `Handler` 绑定到它的 Looper。回到加载脚本和点击按钮的例子，下面两次 `post` 里的代码会在同一条 JS 线程上执行。

```java
HandlerThread thread = new HandlerThread("JS");
thread.start();
Handler js = new Handler(thread.getLooper());

js.post(() -> loadScript());
button.setOnClickListener(v -> js.post(() -> handleClick()));
```

`HandlerThread` 在线程入口调用 `Looper.prepare()`，为当前线程准备 Looper 和消息队列，再调用 `Looper.loop()` 进入循环。每轮循环都向队列取下一条可执行的消息，再交给目标 Handler 分发。用 `post` 提交的 Runnable 就保存在消息里。[Looper.java](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/os/Looper.java#L220)

### 队列里已经有消息，为什么还要唤醒？

假设 JS 线程刚设置了一个 200 毫秒后执行的定时任务。过了 10 毫秒，用户点击按钮。要是线程按原计划睡足 200 毫秒，点击回调就要多等约 190 毫秒。

以 Android 14 的普通消息为例，`MessageQueue.next()` 根据下一条消息的执行时间计算等待时长。点击回调入队后排到了原来的定时任务前面，队列发现线程正在等待，就调用 `nativeWake()`。如果新任务排在原来的定时任务后面，沿用原来的唤醒时间就够了。[MessageQueue.java](https://github.com/aosp-mirror/platform_frameworks_base/blob/android-14.0.0_r1/core/java/android/os/MessageQueue.java#L529)

```text
主线程                                  JS 线程
Handler.post(handleClick)               MessageQueue.next()
    ↓                                       ↓
MessageQueue.enqueueMessage()           nativePollOnce()
    ↓                                       ↓
nativeWake()                            epoll_wait() 等待中
    ↓                                       ↑
写入 eventfd ────────────────────────────────┘
                                        重新检查消息队列
                                            ↓
                                        Handler.dispatchMessage()
                                            ↓
                                        执行 handleClick()
```

这里的 `nativePollOnce()` 通过 [JNI](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/jni/android_os_MessageQueue.cpp#L114) 进入 Native Looper。它把专门用于唤醒的 `eventfd` 注册到 `epoll`。另一条线程往这个描述符写入计数值，它就变成可读，`epoll_wait()` 随之返回。Native Looper 读走计数，Java 层重新检查队列，找到已经到期的点击消息。原来的定时任务仍留在队列里。[Looper.cpp](https://github.com/aosp-mirror/platform_system_core/blob/master/libutils/Looper.cpp#L205)

这和前面 RN 的投递过程很像。Runnable 留在 Java 消息队列里，跨线程通知只负责让等待提前结束。用 `epoll` 还有一个好处，同一次等待也能监听其他已注册的文件描述符。线程空闲时，消息通知、文件描述符就绪或超时都可以让它继续执行。

## 四种事件循环放在一起看

| 职责 | Apple CFRunLoop（RN 用法） | 本文的 C++ TaskLoop | Chromium 普通 Blink Worker | Android HandlerThread |
|---|---|---|---| --- |
| 驱动循环 | `CFRunLoopRunInMode` | `run()` 里的 `for (;;)` | `base::RunLoop` 和 `MessagePumpDefault` | `Looper.loop()` |
| 保存任务 | RunLoop 的 Block 链表 | `std::queue` | `SequenceManager` 管理的任务队列 | `MessageQueue` |
| 空闲时等待 | `mach_msg` | `condition_variable::wait` | `WaitableEvent::TimedWait` | `nativePollOnce` → `epoll_wait` |
| 通知有新任务 | `CFRunLoopWakeUp` | `notify_one()` | `WaitableEvent::Signal` | 按需写入 `eventfd` |
| 请求退出 | `CFRunLoopStop` | `stop()` 设置退出标记并通知 | `base::RunLoop::Quit` | `quit()` 或 `quitSafely()` |

再看开头那次点击。加载脚本的函数早已返回，JS 线程仍停在事件循环的等待点。用户点击按钮后，提交方把任务放进队列，唤醒线程。线程恢复执行，从队列里取出任务，调用脚本注册的函数。中间那十秒，线程可以一直睡着。

如果只需要让一条线程反复接收任务，一个任务队列加上等待和唤醒机制就够了。要让任务按时执行，就得算出下一次最晚该睡到什么时候。要让滚动期间只处理部分事件，就需要像 Mode 这样的筛选规则。要在多个队列之间决定先做哪件事，就有了 Chromium 里任务调度器的职责。
