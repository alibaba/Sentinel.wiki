## Contents

* ["Hello world"](https://github.com/alibaba/Sentinel/wiki/How-to-Use#hello-world)
* [Resource](https://github.com/alibaba/Sentinel/wiki/How-to-Use#resource)
* [How it works](https://github.com/alibaba/Sentinel/wiki/How-it-works)
* [Flow Control & Shapping](https://github.com/alibaba/Sentinel/wiki/Flow-Control-&-Flow-Shaping)
* [Flow Shaping: Pace Limiter](https://github.com/alibaba/Sentinel/wiki/Flow-Shaping:-Pace-Limiter)
* [Flow Shaping: Warm Up](https://github.com/alibaba/Sentinel/wiki/Flow-Shaping:--Warm-Up)
* [Degrade](https://github.com/alibaba/Sentinel/wiki/Degrade)
* System Protection
* Admin Console
* [Rules Management](https://github.com/alibaba/Sentinel/wiki/Dynamic-Rule-Configuration)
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

Demos can be found in: [demo](https://github.com/alibaba/Sentinel/tree/master/demo)

## Resource

Resource is the key concept in sentinel. It can be anything in java code, a method, a service, or even a code snippet. Once a block is wrapped by API `SphO.entry(Resource name)` and `entry.exit()`  or `SphO.entry("HelloWorld")` and 'entry.exit()', a resource is created. For resources, sentinel provides real time metrics, and dynamic rules.

Besides hard code API, Sentinel also provides proxies or AOP for most popular frameworks, you can use it without too much invasion. 

## 