Index:


# Sentinel是什么

在分布式环境中，服务需要有一定的保护能力。Sentinel是一个库，它通过实时统计服务的状态，来控制入口流量允许通过的个数或者调整入口流量的速度，从而保证服务不会被超过服务能力预期的流量或者被不可靠的下游依赖拖垮。

## Sentinel的历史

* 2013年，Sentinel诞生。它的功能主要集中在控制入口流量控制
* 2014-2017年，Sentinel在阿里巴巴集团内部迅速发展，成为了基础的模块，覆盖了所有的核心场景。在这段时间，Sentinel积累了大量的流量归整场景以及对应的最佳实践
* 2018年，Sentiel开始开源

# Sentinel可以做什么
Sentinel用于解决下面的场景:
* 控制流量的个数和速度,请求并发数等

|<img src="https://github.com/alibaba/Sentinel/wiki/image/limitflow.gif" width="300" height="300" />|
<img src="https://github.com/alibaba/Sentinel/wiki/image/limitflow.gif" width="300" height="300" />|

* 通过RT, Exception比例，实时的判断服务链路中不可靠的点，进行降级
* 通过机器系统负载，控制入口流量，让系统服务能力和入口流量达到最佳平衡
* 实时监控，警报和配置

1. 流量塑性

2. 并发控制

3. 系统负载平衡

4. 降级

# Sentinel是如何实现目标的

* 对主流框架提供适配或者显示的API,来对需要保护的代码块进行实时统计，调用链路分析
* 根据预设的规则，结合上面的统计信息，来对流量进行控制

更详细的信息可以参考: