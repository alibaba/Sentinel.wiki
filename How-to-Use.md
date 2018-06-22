## Contents

* ["Hello world"](https://github.com/alibaba/Sentinel/wiki/How-to-Use#hello-world)
* [Resource]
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

## 