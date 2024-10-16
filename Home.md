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
