Welcome to the parallel_computing_note wiki!

# 第一章&第二章&作业

## parallel programming ideas

- Idea #1:
Superscalar execution: processor automatically finds **independent instructions**in an instruction sequence and executes them in parallel on multiple execution units!(single instruction multiple data)

## SIMD (Single Instruction, Multiple Data)

采用一个控制器来控制多个处理器，同时对一组数据（又称“数据向量”）中的每一个分别执行相同的操作从而实现空间上的并行性的技术。

## static_cast 

static_cast 是 C++ 中用于类型安全转换的运算符。此处用来将 void* 类型的指针 threadArgs 转换为 WorkerArgs* （一个结构体）类型的指针。因为线程启动时传入的参数通常是 void* 类型，所以需要将其转换为特定的结构体类型才能访问其中的字段。

## pthread_create 函数
pthread_create 函数用于创建线程。其第一个参数是指向线程函数的指针，第二个参数是传递给线程函数的参数。第三个参数是指向 pthread_attr_t 结构体的指针，用于设置线程的属性。第四个参数是指向 pthread_t 类型的指针，用于存储线程的 ID。

## pthread_join 函数
pthread_join 函数用于等待线程结束。其第一个参数是 pthread_t 类型的线程 ID，第二个参数是指向返回值指针的指针，用于存储线程的返回值。

## vectorization

1. 向量化：将一个计算任务分解为多个小任务，并将这些小任务同时执行，从而提高计算效率。
2. 向量化的优点：
   - 并行化：通过并行化，可以提高计算效率。
   - 减少内存占用：通过向量化，可以减少内存占用，提高计算效率。
   - 降低功耗：通过向量化，可以降低功耗，提高计算效率。
3. 向量化的实现方法：
   - 循环展开：将一个循环展开成多个小循环，每个小循环执行一个元素的计算任务。
   - 矢量化指令：使用矢量化指令，如 SSE、AVX，可以一次执行多个元素的计算任务。
   - 向量库：使用向量库，如 BLAS、LAPACK，可以自动生成矢量化指令。

## CPU 的 SIMD 执行单元

SIMD：Single Instruction, Multiple Data 是Cpu的一种指令集架构，它允许在一个时钟周期内执行多个数据元素的相同指令。

现代 CPU 通常都有多个 SIMD 执行单元，每个单元都有自己的执行栈、局部变量、寄存器等。当程序需要处理多个数据时，这些单元可以并行执行这些数据，从而提高计算效率。

##  ISPC execution model

ISPC 是一种专门为科学计算设计的编程语言，其执行模型与 CUDA 类似，但又有所不同。ISPC 采用了一种称为“向量化”的技术，即将一个计算任务分解为多个小任务，并将这些小任务同时执行，从而提高计算效率。

其语言与c类似，但与 C 语言不同，ISPC 程序的多个程序实例总是在 CPU 的 SIMD 执行单元上并行执行。

ISPC 的执行模型如下：

1. 编译器：ISPC 编译器将 ISPC 代码编译成机器代码，并生成一个可执行文件。
2. 运行时：运行时负责管理并调度线程，并将数据分发给线程。
3. 线程：线程是执行计算任务的实体。每个线程都有自己的执行栈、局部变量、寄存器等。
4. 向量化：ISPC 采用了向量化技术，将一个计算任务分解为多个小任务，并将这些小任务同时执行。

## 使用 ISPC 进行并行编程的效果

使用 8 宽 AVX2 向量指令意味着每个 SIMD 指令可以同时处理 8 个数据元素。假设程序的计算能够有效利用 SIMD 指令，并且没有任何瓶颈，那么理想情况下，速度提升可以接近 8 倍。

理想与实际观察的差距
尽管理论上可以达到接近 8 倍的加速，但在实际运行中，可能会观察到速度提升低于这个理想值（我这里速度提升只有5倍左右）。原因包括：

分支和条件语句：Mandelbrot 计算过程中可能涉及分支（例如，检查是否超出迭代次数），这会导致 SIMD 执行效率下降，因为不同的线程可能需要执行不同的路径。

计算的非均匀性：图像的不同部分具有不同的复杂度，有些区域计算简单，而有些区域则更复杂。这会导致某些 SIMD 处理单元处于空闲状态，降低了整体性能。

内存带宽限制：处理大量数据时，内存带宽可能成为瓶颈。即使计算能够并行化，内存访问的速度可能会影响整体性能。
![内存带宽影响](picture/lateness_causedby_memory.png)

数据依赖性：如果计算中的某些部分依赖于前面的结果，可能会导致更多的串行化，限制并行化的效果。


## task in ISPC

ISPC 的 SPMD 执行模型和 foreach 机制有助于创建利用 SIMD 处理的程序。该语言还提供了启动机制，通过一种轻量级的线程形式（称为任务task）在 ISPC 计算中**利用多个内核**。

e.g

```ispc
task void mandelbrot_ispc_task(uniform float x0, uniform float y0, 
                               uniform float x1, uniform float y1,
                               uniform int width, uniform int height,
                               uniform int rowsPerTask,
                               uniform int maxIterations,
                               uniform int output[])
{

    // taskIndex is an ISPC built-in
    
    uniform int ystart = taskIndex * rowsPerTask;
    uniform int yend = min(ystart + rowsPerTask, height);
    
    uniform float dx = (x1 - x0) / width;
    uniform float dy = (y1 - y0) / height;
    
    foreach (j = ystart ... yend, i = 0 ... width) {
            float x = x0 + i * dx;
            float y = y0 + j * dy;
            
            int index = j * width + i;
            output[index] = mandel(x, y, maxIterations);
    }
}

```

同样的8宽AVX2指令，加速速度：
- (5.04x speedup from ISPC)
- (9.67x speedup from task ISPC)

## foreach 机制 和 launch mechanism

ISPC 的 foreach 机制允许在程序中定义一个循环，并将其展开为多个 SIMD 指令。

launch mechanism 用于启动 ISPC 程序中的任务。可以指定thread数量，并将任务分发给线程。

e.g
launch[threadCount] mandelbrot_ispc_task(x0, y0, x1, y1,
                                     width, height,
                                     rowsPerTask,
                                     maxIterations,
                                     output);

## 多核处理器：

- idea1:不要使用晶体管来提高处理器逻辑的复杂程度，从而加速单个指令流（例

如，无序和推测操作） 而是使用增加晶体管数量来为处理器添加更多核心

但另一方面每个核运行指令时相比于单核处理器会降速

## 并行运算下的条件分支

1. 条件分支：当条件分支语句出现在并行代码中时，会导致串行化。
2. 解决方案：
   - 使用分支预测技术：通过预测分支的结果，可以减少分支指令的执行。
   - 使用循环展开：将循环展开为多个小循环，每个小循环执行一个元素的计算任务。
   - 使用向量化指令：使用矢量化指令，如 SSE、AVX，可以一次执行多个元素的计算任务。
   - 使用向量库：使用向量库，如 BLAS、LAPACK，可以自动生成矢量化指令。
  

## 总结
▪ 超标量(superscala)：利用指令流中的 ILP。并行处理来自同一指令流的不同指令（在内核内）
   - 硬件在执行期间自动发现并行性
▪ SIMD：由同一指令控制的多个 ALU（在内核内）
   - 适用于数据并行工作负载：分摊多个 ALU 的控制成本
   - 由编译器（显式 SIMD）或硬件在运行时（隐式 SIMD）进行矢量化
▪ 多核：使用多个处理内核
   - 提供线程级并行性：在每个内核上同时执行完全不同的指令流
   - 软件创建线程以向硬件公开并行性（例如，通过线程 API）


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


# assignment 2 

## A primer on c++ Synchronization 

- new一个class:构造一个类，返回一个指针。

- delete一个class:删除一个类，释放内存。

- virtual 关键字：虚函数，类似java interface, 但类可以继承多个虚函数，可以实现多态。

- volatile 关键字：volatile 变量的值在程序运行过程中不会被缓存，每次都从内存中读取。

- ~function(): 析构函数，当对象被删除时调用。比如function()的实现是生成某东西，~function()的实现是释放该东西。

- std::thread(function, args): 其中function为线程函数，args为线程函数的参数。

### wrapped class for mutex

For those interested, C++ provides a number of wrapper classes that are designed to reduce bugs when using locks 
(e.g., forgetting to unlock a mutex).

#### std::unique_lock

std::unique_lock :独占锁，用于保护临界区资源。

底层实现std::lock_guard 这种灵活性是通过内部维护两个主要成员变量来实现的：
- 指向互斥量的指针：
这个指针指向被 std::unique_lock 管理的互斥量。
通过这个指针，std::unique_lock 可以调用互斥量的 lock、unlock 等方法来实现锁的管理。
- 布尔值标记（拥有锁的标记）：
这个布尔值用于标记 std::unique_lock 对象是否当前拥有互斥量的锁。如果拥有锁，该值为 true；否则为 false。
这个标记允许 std::unique_lock 正确地管理锁的状态，确保在析构时只有当它拥有锁时才会释放锁。

作者：大橘为重
链接：https://www.zhihu.com/question/434919931/answer/3388786404
来源：知乎
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。

下面是一些常见的使用场景及对应的C++简单示例
   **一、延迟锁定（Deferred Locking）**
   有时候，我们可能希望延迟锁定互斥量，直到真正需要的时候再去锁，时机由自己决定。
   ```c++
#include <iostream>
#include <mutex>
#include <thread>

std::mutex mtx;

void do_something() {
    std::cout << "Doing some work 123..." << std::endl;
}

void deferred_lock_example() {
    std::unique_lock<std::mutex> lock(mtx, std::defer_lock); // 延迟锁定
    
    // 在锁定之前可以做一些工作
    do_something();
    
    lock.lock(); // 现在锁定互斥量
    std::cout << "Mutex is locked locked locked !" << std::endl;
    // 在这里执行需要互斥量保护的操作
    
    // unique_lock 的析构函数会自动释放锁
}

int main() {
    std::thread t(deferred_lock_example);
    t.join();
    return 0;
}
```


**二、尝试锁定（Try-lock）**

在某些情况下，如果无法立即获得锁，我们可能不希望阻塞当前线程。std::unique_lock 提供了 try_lock 方法，允许尝试锁定互斥量，如果锁定成功则继续执行；如果互斥量当前被另一个线程锁定，则不阻塞当前线程，而是立即返回失败。#include <iostream>
```c++
#include <mutex>
#include <thread>
#include <chrono>

std::mutex mtx;

void try_lock_example() {
    std::unique_lock<std::mutex> lock(mtx, std::defer_lock); // 使用 std::defer_lock 延迟锁定
    
    // 尝试锁定互斥量
    if (lock.try_lock()) {
        std::cout << "Lock acquired." << std::endl;
        // 在这里执行需要互斥量保护的操作
        
        // unique_lock 的析构函数会自动释放锁
    } else {
        std::cout << "Failed to acquire the lock." << std::endl;
    }
}

int main() {
    // 首先锁定互斥量
    mtx.lock();
    
    std::thread t(try_lock_example);
    t.join();
    
    // 确保在主线程释放互斥量之前子线程能尝试锁定互斥量
    std::this_thread::sleep_for(std::chrono::seconds(1));
    
    // 释放互斥量
    mtx.unlock();

    std::cout << "main thread unlock done..........." << std::endl;

    std::thread t2(try_lock_example);
    t2.join();

    return 0;
}
```

#### std::lock_guard

lock_guard 的主要作用:

- 自动加锁和解锁：使用 lock_guard 可以在创建时自动加锁互斥量，并在对象销毁时自动解锁，避免手动管理锁的复杂性。
- 异常安全：在发生异常时，lock_guard 的析构函数会自动释放锁，从而防止死锁。
- 简化代码：使用 lock_guard 使得代码更简洁，减少了锁定和解锁的显式调用。

```c++
#include <iostream>
#include <mutex>
#include <thread>

std::mutex mtx; // 创建一个互斥量
int shared_resource = 0; // 共享资源

void increment() {
    std::lock_guard<std::mutex> lock(mtx); // 自动加锁
    ++shared_resource; // 临界区
    // lock_guard 在作用域结束时自动解锁
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);

    t1.join();
    t2.join();

    std::cout << "Shared Resource: " << shared_resource << std::endl;
    return 0;
}
```
lock_guard 不能被复制或移动，所以它是非复制的（non-copyable）。这是为了确保每个 lock_guard 实例都唯一且具有明确的生命周期。
如果需要在同一作用域中重新锁定不同的互斥量，应使用其他方法，如 std::unique_lock，它允许更灵活的锁定和解锁操作。

// 临界区：一段需要保证互斥访问的代码区域


### std::conditional_variable
 std::conditional_variable :条件变量，用于线程间同步。

 条件变量管理等待条件成立（例如，事件发生）的线程列表，并允许其他线程通知等待线程感兴趣的事件已发生。条件变量与互斥锁结合使用时，提供了一种在线程之间发送通知的简便方法。

使用时需要一个互斥锁来保护共享数据，以及一个条件变量来等待通知

```c++
std::mutex mtx;
std::condition_variable cv;
bool ready = false;
```

条件变量有两个操作：wait()与notify()

线程调用 wait(lock) 来表示它希望等待另一个线程的通知。请注意，互斥锁（包装在 std::unique_lock 中）被传递给对 wait() 的调用。当线程收到通知时，条件变量将获取锁。这意味着当对 wait() 的调用返回时，调用线程是锁的当前持有者。通常，锁用于保护共享变量，线程现在需要检查该变量以确保它正在等待的条件为真。

1.
wait()	This function tells the current thread to wait till the condition variable is notified.

wait(lock,predicate):lock指的是互斥锁，predicate是一个函数或表达式，当predicate为false时，线程将被阻塞。当predicate为true时，线程将被唤醒。

2.
wait_for()	This function tells the current thread to wait for some specific time duration. If the condition variable is notified earlier than the time duration, the thread awakes. The time is specified as relative time.

3
wait_until()	This function is similar to the wait_for() but here, the time duration is defined as the absolute time.

4
notify_one()	This function notifies one of the waiting threads that the shared resource is free to access. The thread selection is random.

5
notify_all()                  	This function notifies all of the threads.


```c++
// C++ Program to illustrate the use of Condition Variables
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <thread>

using namespace std;

// mutex to block threads
mutex mtx;
condition_variable cv;

// function to avoid spurios wakeup
bool data_ready = false;

// producer function working as sender
void producer()
{
    // Simulate data production
    this_thread::sleep_for(chrono::seconds(2));

    // lock release
    lock_guard<mutex> lock(mtx);

    // variable to avoid spurious wakeup
    data_ready = true;

    // logging notification to console
    cout << "Data Produced!" << endl;

    // notify consumer when done
    cv.notify_one();
}
/*

模拟数据生产过程，使用 this_thread::sleep_for 延迟 2 秒。
使用 lock_guard 锁定互斥锁，以确保对 data_ready 的修改是线程安全的。
设置 data_ready 为 true 表示数据已准备好，并通过 cv.notify_one() 唤醒一个等待的消费者。

*/

// consumer that will consume what producer has produced
// working as reciever
void consumer()
{
    // locking
    unique_lock<mutex> lock(mtx);

    // waiting
    cv.wait(lock, [] { return data_ready; });

    cout << "Data consumed!" << endl;
}
/*
使用 unique_lock 以便在条件变量的等待期间自动释放锁。
调用 cv.wait 等待条件变量，并在 data_ready 为 true 时继续执行。这个等待会自动释放锁，并在被其它线程通知时重新获取锁。
一旦数据准备好，消费者会打印出消费的消息
*/
// drive code
int main()
{
    thread consumer_thread(consumer);
    thread producer_thread(producer);

    consumer_thread.join();
    producer_thread.join();

        return 0;
}
```


### c++ atomics

```c++
std::atomic<int> my_counter;
```

C++ 原子操作（atomics）是对数据的并发访问提供了一种安全的方式，确保在多线程环境中对共享变量的读写不会出现竞态条件。使用原子操作，程序员可以避免使用互斥锁，从而减少线程间的锁竞争，提高性能。

在 C++ 中，原子操作主要通过 std::atomic 模板类提供：

```c++
#include <iostream>
#include <thread>
#include <atomic>
#include <vector>

std::atomic<int> my_counter(0); // 定义一个原子计数器

void increment() {
    for (int i = 0; i < 1000; ++i) {
        my_counter++; // 原子操作，安全地增加计数器
    }
}

int main() {
    const int num_threads = 10;
    std::vector<std::thread> threads;

    // 创建多个线程
    for (int i = 0; i < num_threads; ++i) {
        threads.push_back(std::thread(increment));
    }

    // 等待所有线程完成
    for (auto& th : threads) {
        th.join();
    }

    // 输出计数器的最终值
    std::cout << "Final counter value: " << my_counter.load() << std::endl;
    return 0;
}
```

原子操作：使用 my_counter++ 进行计数时，该操作是线程安全的，**即使多个线程同时修改 my_counter，也不会发生数据竞态。**

读取值：可以使用 my_counter.load() 来读取当前的值。

性能：原子操作通常比使用锁更高效，因为它们避免了线程的上下文切换和加锁的开销。

简单性：在不需要复杂的同步机制时，原子操作使得代码更简单和直观。

注意事项：

原子操作仅适用于简单的共享数据更新。如果涉及复杂的操作（如检查-修改），仍然需要使用锁来确保数据一致性。

有关atomic的存取计算都有相应的原子操作，如std::atomic_fetch_add()、std::atomic_fetch_sub()等。