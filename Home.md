# Sentinel: The Flow Sentinel of Your App


# What Is Sentinel?

With the popularity of distributed systems, the stability between services is becoming more important than ever before. Sentinel takes "flow" as breakthrough point, and  wrap points of access between methods, services, even code snippets, 
and works on multiple fields including flow control, concurrency, circuit breaking, load protection, to protect service stability.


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

# Features and Design Principles 


# How Does Sentinel Accomplish Its Goals?