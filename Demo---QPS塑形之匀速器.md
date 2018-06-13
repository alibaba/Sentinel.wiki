## 1 概述
匀速器的概念，来自[Leaky Bucket](https://en.wikipedia.org/wiki/Leaky_bucket). 对应[QPS塑性](https://github.com/alibaba/Sentinel/wiki/%E9%99%90%E6%B5%81#22-qps%E5%A1%91%E5%9E%8B%E9%99%90%E6%B5%81)中的`匀速器`的概念。它的中心思想是，以固定的间隔时间让请求通过。当请求到来的时候，如果当前请求距离上个通过的请求通过的时间间隔少于预设值，则让当前请求通过；否则，计算当前请求的预期通过时间，如果该请求的预期通过时间小于规则预设的timeout时间，则该请求会等待直到预设时间到来通过；反之，则马上抛出阻塞异常。

这种方式适合用于请求以突刺状来到，这个时候我们不希望一下子把所有的请求都通过，这样可能会把系统压垮；同时我们也期待系统以稳定的速度，逐步处理这些请求，以起到“削峰填谷”的效果，而不是拒绝所有请求。

例如，如果系统使用Apache MQ来收发消息，系统在某个时间突然收到大量时间。我们希望以固定的速率来处理消息，而不是一下子拒绝这些消息。这个时候可以使用`匀速器`，也就是`排队`。

## 2 如何运行例子

[匀速器Demo](https://github.com/alibaba/Sentinel/blob/master/demo/src/main/java/com/alibaba/csp/sentinel/demo/flow/WarmUpFlowDemo.java)是一个如何使用匀速器的例子。这个例子示范的步骤如下:
1. `paceFlowRule()`这个函数里面，通过设置下面几个参数:

```
rule1.setGrade(RuleConstant.GRADE_QPS);
rule1.setControlBehavior(RuleConstant.CONTROL_BEHAVIOR_RATE_LIMITER);
rule1.setCount(10);
rule1.setMaxQueueingTimeMs(20*1000);
```
让匀速器生效。注意，当匀速器生效的时候，规则的限流类型一定是`RuleConstant.GRADE_QPS`,否则该规则将不生效。当count=10的时候，则代表一秒匀速的通过10个请求，也就是每个请求平均间隔 1000/10 =100ms;每一个请求的最长等待时间为20*1000ms, 20s.

2. `simulatePulseFlow()`这个函数，模拟了几乎同时到来的100个请求

3. 效果

我们来看一下运行结果:
```
下面的输出以逗号分隔，第一栏位通过的时间，第二栏为等待的时间
....
1528872403887 pass, cost 9348
1528872403986 pass, cost 9469
1528872404087 pass, cost 9570
1528872404187 pass, cost 9642
1528872404287 pass, cost 9770
1528872404387 pass, cost 9848
1528872404487 pass, cost 9970
done
pass:100 block:0
```

我们可以看到，这100个请求，都以匀速100ms的速度依次通过，并且没有阻塞。

4.和默认的行为对比
我们通过`defaultFlowRule()~里，将该规则设为`RuleConstant.CONTROL_BEHAVIOR_RATE_LIMITER`，再运行同样的流量。这个时候检查结果，将会发现同样的流量，默认行为仅会通过10个。

