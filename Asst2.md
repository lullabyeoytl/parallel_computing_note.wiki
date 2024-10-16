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