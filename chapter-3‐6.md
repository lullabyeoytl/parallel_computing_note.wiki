# 第三章

## 利用线程来解决延迟问题

任务之间存在例如内存延迟（例如大缓存导致的未命中延迟）等因素导致的延迟，比如说延迟是36ms,任务执行是6ms

那么我开6个线程我可以达到利用率100%

**idea1**

当一个线程必须等待长延迟操作完成时，具有多个硬件线程的处理器可以通过执行来自其他线程的指令来避免停顿。

注意：多线程不会改变内存操作的延迟，只是不再导致处理器利用率降低。

**idea2**

多线程处理器通过执行来自其他线程的算术来隐藏内存延迟。

每次内存访问需要更多算术的程序需要更少的线程来隐藏内存停顿。


# 第四章 

同步屏障(Barrier)是并行计算中的一种同步方法。对于一群进程或线程，程序中的一个同步屏障意味着任何线程/进程执行到此后必须等待，直到所有线程/进程都到达此点才可继续执行下文。

pthread_barrier_wait()函数用于等待所有线程到达同步屏障。


# 第五章 Programing for high performance computing

## always implement the simplest solution first, then measure performance to  determine if you need to optimize further.

(only if the performance is not good enough for your application)

(sometimes complex solutions can be slower )

## balance workload

### static partitioning

将任务分成固定数量的子任务，并将这些子任务分配给线程。
这点像作业一的思想，根据线程工作时间长短来分配每个线程任务大小。

### dynamic partitioning

只要有空闲的线程，就将任务分配给线程。（不必是同时的）


## increase task granularity(增加任务粒度)

将任务细分为更小的任务，并将这些任务分配给线程。

但也不能过小，否则会导致线程切换过多，降低性能。

摘要
▪ 挑战：实现良好的工作负载平衡
- 希望所有处理器始终工作（否则资源将处于闲置状态！）
- 但希望以低成本实现这种平衡
- 尽量减少计算开销（例如，调度/分配逻辑）
- 尽量减少同步成本
▪ 静态分配与动态分配
- 实际上，这不是非此即彼的决定，而是一系列选择
- 尽可能预先了解工作负载，以减少负载不平衡和任务管理/
同步成本（在极限情况下，如果系统知道一切，则使用完全静态分配）


## fork-join parallelism

fork-join模型是一种并行编程模型，其中一个任务（称为“fork”）创建多个子任务，并等待子任务完成后再继续执行。

The Cilk programming language provides a simple extension to the C and C++ languages that allow programmers to expose logically parallel tasks. Cilk extends C and C++ with three keywords: cilk_spawn, cilk_sync, and cilk_for. This page describes the Cilk language extension.

### cilk_spawn

The cilk_spawn keyword is used to create a new task. It is followed by a statement that is executed in parallel. The new task is added to a task queue, and the current task continues executing without waiting for the new task to complete.

![cilk_spawn](picture/cilk-spawn%20in%20quick%20sort.png)

In the simplest usage of cilk_spawn, parallel work is created when cilk_spawn precedes the invocation of a function, thereby causing the function to be spawned. The semantics of spawning differ from a C/C++ function or method call only in that the parent continuation — the code immediately following the spawn — is allowed to execute in parallel with the child, instead of waiting for the child to complete as is done in C/C++. 
(c++ 中就是简单的按命令顺序执行)

Main idea: expose independent work (potential parallelism) to the system using
cilk_spawn
▪ Recall parallel programming rules of thumb
- Want at least as much work as parallel execution capability (e.g., program should probably spawn at least as
much work as needed to ﬁll all the machine’s processing resources)
- Want more independent work than execution capability to allow for good workload balance of all the work onto
the cores
- “parallel slack” = ratio of independent work to machine’s parallel execution capability (in practice: ~8 is a
good ratio)
- But not too much independent work so that granularity of work is too small (too much slack incurs overhead of
managing ﬁne-grained work)

### cilk_sync
A function cannot safely use the values returned by its spawned children until it executes a cilk_sync statement, which suspends the function until all of its spawned children return. The cilk_sync is a local "barrier," not a global one as, for example, is used in message-passing programming. In fib, the cilk_sync prevents the execution of fib from continuing past the cilk_sync until the spawned invocation of fib(n-1) has returned.


## scheduling in parallel programming

- 有空闲线程就从当前任务里选择任务分配
- run queue: 任务队列，存放等待运行的任务
- Run child ﬁrst (“continuation stealing”)(like "dfs")
- Work queue implemented as a dequeue (double ended queue)
  - Local thread pushes/pops from the “tail” (bottom)
  - Remote threads steal from “head” (top)


Cilk uses greedy join scheduling
▪ Greedy join scheduling policy
- All threads always attempt to steal if there is nothing to do
- Threads only go idle if there is no work to steal in the system
- Worker thread that initiated spawn may not be thread that executes logic after cilk_sync
▪ Remember:
- Overhead of bookkeeping steals and managing sync points only occurs when steals occur
- If large pieces of work are stolen, this should occur infrequently
- Most of the time, threads are pushing/popping local work from their local dequeue


