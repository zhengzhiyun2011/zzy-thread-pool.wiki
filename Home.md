**欢迎来到zzy-thread-pool的wiki！**
这是一个动态伸缩的线程池。通过`std::future`来进行同步。

# <a id="how-to-use">使用方法</a>

1. [创建线程池](#create-thread-pool)
2. [销毁线程池](#destroy-thread-pool)
3. [添加任务](#add-tasks)

## <a id="create-thread-pool" href="#how-to-use">创建线程池</a>

使用构造函数构造线程池，示例代码如下：

```cpp
#include <chrono>

#include "thread_pool.h"
using ztools::ThreadPool;
using std::operator""s;

int main()
{
    {
        // 默认构造函数，构造一个线程数量区间为[硬件所支持最大并发线程数 / 2,硬件所支持最大并发线程数]，
        // 无任务等待超时时间为1s的线程池
        // 函数原型：ThreadPool();
        ThreadPool pool;
    }

    {
        // 构造一个线程数量区间为[硬件所支持最大并发线程数 / 2,硬件所支持最大并发线程数]，
        // 无任务等待超时时间为10s的线程池
        // 函数原型：ThreadPool(std::chrono::steady_clock::duration timeout_len);
        ThreadPool pool(10s);
    }

    {
        // 构造一个线程数量区间为[1,10]，无任务等待超时时间为1s的线程池
        // 函数原型：ThreadPool(unsigned min_threads_number, unsigned max_threads_number,
        // std::chrono::steady_clock::duration timeout_len = std::chrono::seconds(1));
        ThreadPool pool(1, 10);
    }

    {
        // 构造一个线程数量区间为[1,10]，无任务等待超时时间为5s的线程池
        // 函数原型：ThreadPool(unsigned min_threads_number, unsigned max_threads_number,
        // std::chrono::steady_clock::duration timeout_len = std::chrono::seconds(1));
        ThreadPool pool(1, 10, 5s);
    }

    return 0;
}
```



## <a id="destroy-thread-pool" href="#how-to-use">销毁线程池</a>

通过析构函数销毁线程池。

示例代码：

```cpp
#include "thread_pool.h"
using ztools::ThreadPool;

int main()
{
    {
        ThreadPool pool;  // 创建线程池
        // ...
    }  // 销毁线程池

    return 0;
}
```



## <a id="add-tasks" href="#how-to-use">添加任务</a>

可以通过`add_task`方法添加任务，有两种重载：

1. `template <typename Func, typename... Args> auto add_task(unsigned priority, Func&& func, Args&&... args) -> std::future<decltype(std::forward<Func>(func)(std::forward<Args>(args)...))>;`
2. `template <typename Func, typename... Args> auto add_task(Func&& func, Args&&... args) -> std::future<decltype(std::forward<Func>(func)(std::forward<Args>(args)...))>;`

其中，重载（1）中的`priority`参数是指任务的优先级，任务优先级越高就会被越优先执行。重载（2）采用的是默认的任务优先级，实际上等于`add_task(5, std::forward<Func>(func), std::forward<Args>(args)...);`。

示例代码：

```cpp
#include <iostream>

#include "thread_pool.h"
using std::cout;
using ztools::ThreadPool;

struct Func
{
    constexpr int operator()(int value) const noexcept
    {
        return value;
    }
};

static constexpr int func() noexcept
{
    return 200;
}

int main()
{
    ThreadPool pool;
    auto result1 = pool.add_task(Func{}, 100);
    cout << result1.get() << '\n';
    auto result2 = pool.add_task(3, func);
    cout << result2.get() << '\n';
    auto result3 = pool.add_task([]() { cout << "Hello World!\n"; });
    result3.get();

    return 0;
}
```

输出：

> 100
>
> 200
>
> Hello World!

也可以通过`add_loop`或`add_loop_n`来添加循环任务，它们都有3中重载：

1. `template <typename Iter, typename Func> LoopWaiter add_loop(unsigned priority, std::size_t one_task_processing_number, Iter begin, Iter end, Func&& func);`

2. `template <typename Iter, typename Func> LoopWaiter add_loop(std::size_t one_task_processing_number, Iter begin, Iter end, Func&& func);`

3. `template <typename Iter, typename Func> LoopWaiter add_loop(Iter begin, Iter end, Func&& func);`


这三种重载都要求类型`Iter`满足 ***随机访问迭代器*** 的要求，要求`func`的参数为 ***类型`Iter`的解引用操作符（`*`）的返回类型*** 。
其中，重载（1）的效果为添加一个优先级为`priority`，一个任务处理`one_task_processing_number`遍循环，循环范围为[begin,end)，处理函数为`func`的一个循环任务；重载（2）的效果与重载（1）大致相同，重载（2）不用指定循环任务的优先级，创建的循环任务的优先级为 **默认优先级** （默认优先级为5）；重载（3）的效果与重载（1）也大致相同，不同的是不用指定循环任务优先级和单任务处理的循环遍数，其创建的循环任务的优先级为 **默认优先级** （默认优先级为5），单任务处理的循环遍数为 **默认单任务处理循环遍数** （默认单任务处理循环遍数为15）。

`add_loop_n`与`add_loop`的效果大致相同，也有3种重载：

1. `template <typename Iter, typename Func> LoopWaiter add_loop_n(unsigned priority, std::size_t one_task_processing_number, Iter begin, std::size_t n, Func&& func);`
2. `template <typename Iter, typename Func> LoopWaiter add_loop_n(std::size_t one_task_processing_number, Iter begin, std::size_t n, Func&& func);`
3. `template <typename Iter, typename Func> LoopWaiter add_loop_n(Iter begin, std::size_t n, Func&& func);`

这三种重载都要求类型`Iter`满足 ***前向迭代器*** 的要求，要求`func`的参数为 ***类型`Iter`的解引用操作符（*）的返回类型*** 。
其中，重载（1）的效果为添加一个优先级为`priority`，一个任务处理`one_task_processing_number`遍循环，循环范围为[begin,begin+n)，处理函数为`func`的一个循环任务；重载（2）和重载（3）类似于`add_loop`方法中的重载（2）和重载（3）。

以上这两个方法都不对`func`函数的返回值做要求，如果`func`有返回值，那么返回值将被忽略。这两种方法的返回值类型为`LoopWaiter`，可默认/复制/移动构造，只有一个公开方法：`void wait();`可以用于等待循环任务结束。

示例代码：

```cpp
#include <iostream>
#include <vector>

#include "thread_pool.h"
using std::cout;
using std::vector;
using ztools::ThreadPool;

int main()
{
    ThreadPool pool;
    vector<int> arr(10, 3);
    auto waiter = pool.add_loop(arr.begin(), arr.end(), [](int& e) { e += 2; });
    // 等价于：
    // auto wait = pool.add_loop(arr.begin(), arr.size(), [](int& e) { e += 2; });
    waiter.wait();
    
    for (const auto& e : arr) {
        cout << e << ' ';
    }
    
    cout << '\n';
    
    return 0;
}
```

输出：

> 5 5 5 5 5 5 5 5 5 5
