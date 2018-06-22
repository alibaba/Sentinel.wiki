## Contents

* ["Hello world"](https://github.com/alibaba/Sentinel/wiki/How-to-Use#hello-world)
* [Resource & Strategy]
* [How it works](https://github.com/alibaba/Sentinel/wiki/How-it-works)
* [Flow Control & Shapping](https://github.com/alibaba/Sentinel/wiki/Flow-Control-&-Flow-Shaping)
* [Flow Shaping: Pace Limiter](https://github.com/alibaba/Sentinel/wiki/Flow-Shaping:-Pace-Limiter)
* [Flow Shaping: Warm Up](https://github.com/alibaba/Sentinel/wiki/Flow-Shaping:--Warm-Up)
* [Degrade](https://github.com/alibaba/Sentinel/wiki/Degrade)
* System Protection
* Admin Console
* Rules Management
* Extension
* [Adapt to Other Frameworks]
* Demos 
* [Trouble Shooting & Logs](https://github.com/alibaba/Sentinel/wiki/Logs)

## "Hello world"

The following  is a basic “Hello World” implementation of a resource definition:
```java

public void helloWorld() {
	Entry entry = null;
	try {
		// Resource name that can identify the protected logic
		entry = SphU.entry("HelloWorld");
		/**
		 * BIZ Logic that need protection
		 */
	} catch (BlockException e) {
		/**
		 * Fail to enter, blocked by rules
		 */
	} finally {
		if (entry != null) {
			entry.exit();
		}
	}
}

```

or we can also use 'if' and 'else' to define resource:
```java
public void helloWorld(){
  if(SphO.entry("HelloWorld")){
    try {
      /**
      *  BIZ Logic that need protection
      */
    } finally {
      SphO.exit();
    }
  }else{
   /**
	 * Fail to enter, blocked by rules
   */
  }
}
```

## Resource & Strategy
sentinel有两个基础概念:资源和策略，对特定的资源采取不同的控制策略，起到保障应用稳定性的作用。sentinel提供了多个默认切入点覆盖了大部分使用场景，保证对应用的低侵入性；同时也支持硬编码或者自定义aop的方式来支持特定的使用需求。sentinel提供了全面的运行状态监控，实时监控资源的调用情况（qps、rt、限流降级等信息）。

## 