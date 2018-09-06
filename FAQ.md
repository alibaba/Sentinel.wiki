此处会列出关于 Sentinel 的常见问题以及相应的注意事项和解决方案。

感谢以下热心贡献者参与整理：**宸明，谢佶含**

# 目录

- [常见问题](#常见问题)
- [配置相关](#配置相关)
- [Sentinel 核心功能相关](#sentinel-核心功能相关)
- [Sentinel Transport / Dashboard 相关](#sentinel-transportdashboard-相关)
- [规则存储与 DataSource 相关](#规则存储与动态规则数据源datasource)
- [其它](#其它)

# 常见问题

- [应用如何接入 Sentinel Dashboard？为何我的应用没有出现，或者没有监控数据？](#q-sentinel-控制台没有显示我的应用或者没有监控展示如何排查)
- [在控制台配置的规则存在哪里？为什么应用重启规则就消失了？客户端处配置了动态规则源，但是在 Dashboard 进行推送的时候却没有写到规则源中？](#q-在控制台配置的规则存在哪里为什么应用重启规则就消失了)
- [Sentinel 与 Hystrix 的对比](https://github.com/alibaba/Sentinel/wiki/Sentinel-%E4%B8%8E-Hystrix-%E7%9A%84%E5%AF%B9%E6%AF%94)

# 配置相关

Q: 配置参数如何指定？

A: 可通过 JVM -D 参数指定。除 `project.name` 之外，其余参数还可通过 properties 文件指定，路径为 `${home}/logs/csp/${project.name}.properties`。详见 [启动项配置文档](https://github.com/alibaba/Sentinel/wiki/%E5%90%AF%E5%8A%A8%E9%85%8D%E7%BD%AE%E9%A1%B9)。

---

Q: 可否自定义 properties 文件的位置或日志文件的位置？

A: 后续版本会进行相关支持。

# Sentinel 核心功能相关

Q: 我的服务是基于 Spring Boot 和 Dubbo 编写的，Sentinel 有相应的适配吗？

A: 当然啦，Sentinel 针对常用框架和库进行了适配，包括 Web Servlet、Dubbo、Spring Boot / Spring Cloud、gRPC 等，可以参见 [主流框架的适配](https://github.com/alibaba/Sentinel/wiki/%E4%B8%BB%E6%B5%81%E6%A1%86%E6%9E%B6%E7%9A%84%E9%80%82%E9%85%8D)。

---

Q: Sentinel 的性能如何？只进行埋点不配置规则，仅统计指标信息会有多少性能损耗？

A: 引入 Sentinel 带来的性能损耗非常小。只有在业务单机量级超过 25W QPS 的时候才会有一些显著的影响（10% 左右），单机 QPS 不太大的时候损耗几乎可以忽略不计。性能测试报告见 [Benchmark](https://github.com/alibaba/Sentinel/wiki/Benchmark)。

---

Q: 是否需要在初始化时手工调用 `InitExecutor.doInit()` 方法进行相应的初始化？

A: 不需要，sentinel-core 的 Env 类通过 static 块调用了此方法进行初始化，在首次调用资源时即可触发。一些 demo 中手动调用此方法是为了不让进程退出。

---

Q: 降级规则生效后，除了抛异常之外还有没有其它的处理方式？

A: 可以利用 [Sentinel 注解](https://github.com/alibaba/Sentinel/wiki/%E6%B3%A8%E8%A7%A3%E6%94%AF%E6%8C%81)来配置 fallback 函数，在方法被资源时进行相应处理。另外，对于 Dubbo 适配，我们支持注册全局全局的 fallback 函数，见 [Dubbo 适配文档](https://github.com/alibaba/Sentinel/wiki/%E4%B8%BB%E6%B5%81%E6%A1%86%E6%9E%B6%E7%9A%84%E9%80%82%E9%85%8D#dubbo)。

---

Q: Sentinel 未来会考虑支持分布式链路调用跟踪吗？

A: Sentinel 的核心功能是流量控制和限流降级。分布式链路调用跟踪不是 Sentinel 关注的功能，可以参考其它分布式链路调用跟踪系统。

---

Q: Sentinel 支持集群限流吗？

A: 集群限流功能将在后续版本引入，见 [RoadMap](https://github.com/alibaba/Sentinel/wiki/Roadmap)。

# Sentinel Transport/Dashboard 相关

Q：Sentinel Transport 同一台机器起相同的端口不报错？

A: 对于 `sentinel-transport-simple-http`，默认 8719 端口被占用以后会自动选择下一个端口，直到有可用的端口为止。选择端口时间会比较长，本地如果起多个应用建议自己通过 `csp.sentinel.api.port` 设置端口。

---

#### Q: 已经引入了适配模块（比如 `sentinel-dubbo-adapter`），然而在 Sentinel 控制台上没有找到我的应用？

A: 请确保对应的依赖和参数配置正确。接入控制台需要上报的客户端依赖，如 `sentinel-transport-simple-http`，**不引入相关依赖则无法将相关信息上报到控制台**。参数配置详情请参考 [Sentinel 控制台文档](https://github.com/alibaba/Sentinel/wiki/%E6%8E%A7%E5%88%B6%E5%8F%B0)。

详细的排查步骤请见下面。

---

#### Q: Sentinel 控制台没有显示我的应用，或者没有监控展示，如何排查？

A: Sentinel Dashboard 是一个单独启动的控制台，应用若想上报监控信息给 Sentinel 控制台，需要引入 Sentinel 上报信息的客户端。它们各自有自己的通信端口，其中控制台的端口可通过启动参数 `-Dserver.port=xxxx` 进行配置，而 Sentinel 客户端的端口可以通过启动参数 `-Dcsp.sentinel.api.port` 进行配置（默认是 **8719**）。两者都启动之后，Sentinel 客户端在首次访问资源时会初始化并给控制台发送心跳，之后控制台会通过客户端提供的端口对 Sentinel 客户端进行访问来拉取相关信息。基于此，接入控制台需要的步骤如下：

1. 接入 Sentinel 的应用应该引入 Sentinel 客户端通信的基础 jar 包，如 `sentinel-transport-simple-http`
2. 客户端启动时添加相应的 JVM 参数，包括：
    - 应用名称：`-Dproject.name=xxxx`
    - 控制台地址：`-Dcsp.sentinel.dashboard.server=ip:port`
    - 本地的 Sentinel 客户端端口：`-Dcsp.sentinel.api.port=xxxx`（默认是 8719）
    - 参数配置详情请参考 [Sentinel 控制台文档](https://github.com/alibaba/Sentinel/wiki/%E6%8E%A7%E5%88%B6%E5%8F%B0)。
3. 启动控制台，运行应用，当首次访问对应的资源后等待一段时间即可在控制台上看到对应的应用以及相应的监控信息

**注意**：Sentinel 会在客户端首次调用时候进行初始化，开始向控制台发送心跳包。因此需要确保客户端有访问量，才能在控制台上看到监控数据。另外，还是期待大家养成看日志的好习惯，详见 [日志文档](https://github.com/alibaba/Sentinel/wiki/%E6%97%A5%E5%BF%97)。

* 控制台推送规则的日志默认位于 `${user.home}/logs/csp/sentinel-dashboard.log`
* 客户端接收规则日志默认位于 `${user.home}/logs/csp/record.log`

常用排查问题列表：

* 确认 Dashboard 正常工作
* 检查客户端的启动参数配置是否正确
* 通过日志排查客户端发送心跳包是否正常，是否正常上报给 Dashboard
* 确保 fastjson 的版本和 Sentinel 的依赖版本保持一致
* 通过 `curl IP:port/getRules?type=flow` 等命令查看结果，查看规则是否推送成功
* 发送到客户端的规则格式是否正确，例如确认一下降级规则的表单是否填写完整
* 某些不能访问互联网的坏境比如堡垒机可能导致前端文件无法下载也可能导致图出不来，可以浏览器调试查看到

---

Q: 客户端成功接入控制台后，控制台配置规则准确无误，但是客户端收不到规则或者报错？比如配置的规则 resourceName 正确但却报 resourceName 为空的错误？

A: 排查客户端是否使用了低版本的 fastjson，建议使用和 Sentinel 相关组件一致版本的 fastjson。

---

Q: Sentinel 监控数据能保留多久？控制台聚合的统计数据可否进行持久化？

A: Sentinel 对监控数据的做法是定时落盘在客户端，然后 Sentinel 提供接口去拉取日志文件。所以 Sentinel 在监控数据上理论上是最少存储 1 天以上的数据；然而作为控制台展示，则仅在内存中聚合 5 分钟以内的统计数据，不进行持久化。

我们鼓励大家对 Dashboard 进行改造实现指标信息的持久化，并从其它的存储中（如 RDBMS、时序数据库等）拉取的监控信息，包括实时的和历史的数据。

---

Q: Sentinel 控制台有登录或者细粒度的权限控制功能吗？

A: 目前是没有的，权限控制功能需要自己去定制。

# 规则存储与动态规则数据源（DataSource）

Q: 动态规则数据源分为哪几种？各自的使用场景？

A: 数据源分为只读的数据源（`ReadableDataSource`）和可写入的数据源（`WritableDataSource`）。

- 可写入的数据源一般对应本地存储（如本地文件），从控制台推送规则时可先经 Sentinel 客户端，然后经注册的 WritableDataSource 写入到本地。
- 只读的数据源一般对应远程存储（配置中心等）。对于配置中心，写入的操作不应由数据源进行，数据源仅负责获取配置中心推送的配置并更新到本地。从控制台推送规则的次序应该是 配置中心控制台/Sentinel 控制台 → 配置中心 → Sentinel 数据源 → Sentinel，而不是经 Sentinel 数据源推送至配置中心。**注意由于不同的生产环境可能使用不同的数据源，从 Sentinel 控制台推送至配置中心的实现需要用户自行改造。**

---

#### Q: 在控制台配置的规则存在哪里？为什么应用重启规则就消失了？

A: 在控制台配置的规则是存在内存里面的，没有进行持久化，因此应用重启后规则就消失了。

可以参考 [动态规则文档](https://github.com/alibaba/Sentinel/wiki/%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%99%E6%89%A9%E5%B1%95) 持久化存储规则。

---

Q: 我在客户端处配置了动态规则数据源（如基于 ZooKeeper / Nacos / Apollo 的数据源），然后在控制台处向客户端推送了规则，但是规则并没有写入到对应的数据源中？

A: 远程存储对应的数据源都是**只读**的。对于配置中心类型的数据源（如 ZooKeeper），我们推荐在推送规则时直接推送至配置中心，然后配置中心再自动推送至所有的客户端（即 `Dashboard -> Config Center -> Sentinel DataSource -> Sentinel`），**目前需要自行改造控制台**。对于本地类型的数据源（如文件），则可以向 Handler 注册写入数据源，在推送规则时会一并推送至本地数据源中。

# 其它

---

Q: 编译打包的时候 Maven 报错？

A: 请将 Maven 版本升级至较新版本（3.5.x）再进行构建。
