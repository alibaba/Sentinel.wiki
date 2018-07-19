# Sentinel: The Flow Sentinel of Your App


# What Is Sentinel?

With the popularity of distributed systems, the stability between services is becoming more important than ever before. Sentinel is a library that takes "flow" as breakthrough point, works on multiple fields including flow control, concurrency, circuit breaking, load protection, to protect service stability.

## History of Sentinel
* 2012, Sentinel was first used in Alibaba's application. Its main purpose is for flow control.
* 2013-2017, Sentinel was growing fast, and became a basic component for all applications in Alibaba. It has been used in more than 4000 applications,  and covers almost all core e-commerce scenarios. 
* 2018，Sentinel is ready for opensource。

# Key Concepts of Sentinel

## Resource
Resource is a key concept of Sentinel. It can be anything, such as a service, a method, or even a code snippet.

Once it is wrapped by Sentinel API, it is a resource, and can apply for protections provided by sentinel.

## Rules
How sentinel can protect resource is defined by rules, such as flow control,concurrency, circuit breaking etc. Rules can be dynamic changed, and take effect in real-time.

# Features and Principles 
## Flow Control
Sentinel can make the application to handle random incoming requests to the appropriate shape as needed.
<img src="https://github.com/alibaba/Sentinel/wiki/image/limitflow.gif" width="640" height="360" />

## Principles of Flow Control
Flow control is based on following statistics:
* Calling path between resources
* Runtime metrics such as QPS, thread pool, system load, etc.
* Desired actions to take, such as reject, queue, etc.

Sentinel allow applications combine all these statistics flexibly. 

## Circuit Breaking and Concurrency

Circuit breaking is used to detect failures and encapsulates the logic of preventing a failure from constantly recurring, during maintenance, temporary external system failure or unexpected system difficulties. 

[Netflix](https://github.com/Netflix/Hystrix/wiki#what-problem-does-hystrix-solve) chose the use of threads and thread-pools to achieve isolation. The main benefit of thread pools is that the isolation is clean.

However, Sentinel uses following principles to implement circuit breaking:

### Control max concurrency threads
Unlike using thread pools, Sentinel reduces the impact of unstable resources by restricting the number of concurrent threads.

When response time of a resource becomes longer, threads will start to occupy. When the number of threads accumulates to a certain amount, new incoming requests will be rejected. Vice versa, when the resource restores and become stable, the occupied thread will be reduced as well, and new requests will be accepted. 

Using restricting concurrent threads instead of thread pool can avoid pre-allocating the size of thread pool and avoid the computational overhead such as the queueing, scheduling, and context switching.

### Degrade 
Besides restricting the concurrent threads, downgrade unstable resources by response time is also an effective way to do circuit breaking. When the response time of resource is too long, all access to the resource will be rejected in the specified time window.

