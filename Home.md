# Sentinel: The Flow Sentinel of Your App


# What Is Sentinel?

As distributed systems becoming increasingly popular, the stability between services is becoming more important than ever before. Sentinel is a library that takes "flow" as breakthrough point, works on multiple fields including flow control, concurrency, circuit breaking, load protection, to protect service stability.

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

## Load Protection
Sentinel can be used to protect your server in case system load goes too high.It can achieve a good balance between system load and incoming requests and restore very quickly.

# How Sentinel works
* Provides APIs and adaptations to the popular frameworks to define resources
* Collects run time information and call path of resources
* Define rules in real time 
* Provide real time monitor and extension rules configuration


# Index
* [How to use](https://github.com/alibaba/Sentinel/wiki/How-to-Use)
* [How it works](https://github.com/alibaba/Sentinel/wiki/How-it-works)
* [Flow Control](https://github.com/alibaba/Sentinel/wiki/Flow-Control)
* [Circuit Break](https://github.com/alibaba/Sentinel/wiki/Circuit-Break)
* [System Protection](https://github.com/alibaba/Sentinel/wiki/%E7%B3%BB%E7%BB%9F%E8%B4%9F%E8%BD%BD%E4%BF%9D%E6%8A%A4)
* [Metrics](https://github.com/alibaba/Sentinel/wiki/Metrics)
* [Dashboard](https://github.com/alibaba/Sentinel/wiki/%E6%8E%A7%E5%88%B6%E5%8F%B0)
* [Dynamic Rules](https://github.com/alibaba/Sentinel/wiki/Dynamic-Rule-Configuration)
* [Adapters](https://github.com/alibaba/Sentinel/wiki/%E4%B8%BB%E6%B5%81%E6%A1%86%E6%9E%B6%E7%9A%84%E9%80%82%E9%85%8D)
* [Logs](https://github.com/alibaba/Sentinel/wiki/%E6%97%A5%E5%BF%97)


