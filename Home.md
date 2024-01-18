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

通过`add_task`方法添加任务，有两种重载：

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
