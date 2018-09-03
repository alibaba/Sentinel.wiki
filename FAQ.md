此处会列出关于 Sentinel 的常见问题以及相应的注意事项和解决方案。

感谢以下热心贡献者参与整理：**宸明，谢佶含**

# 目录

- [常见问题](#常见问题)
- [配置相关](#配置相关)
- [Sentinel Core 相关](#)
- [Sentinel Dashboard 相关](#)
- [动态规则数据源（DataSource）相关](#)
- [其它](#其它)

# 常见问题

- [应用如何接入 Sentinel Dashboard？为何我的应用没有出现，或者没有监控数据？](#q-sentinel-控制台没有显示我的应用或者没有监控展示如何排查)
- [在控制台配置的规则存在哪里？为什么应用重启规则就消失了？](#)
- [客户端处配置了动态规则源，但是在 Dashboard 进行推送的时候却没有写到规则源中？](#)
- [Sentinel 与 Hystrix 的对比](https://github.com/alibaba/Sentinel/wiki/Sentinel-%E4%B8%8E-Hystrix-%E7%9A%84%E5%AF%B9%E6%AF%94)

# 配置相关

Q: 配置参数如何指定？

A: 可通过 JVM -D 参数指定。除 `project.name` 之外，其余参数还可通过 properties 文件指定，路径为 `${home}/logs/csp/${project.name}.properties`。详见 [启动项配置文档](https://github.com/alibaba/Sentinel/wiki/%E5%90%AF%E5%8A%A8%E9%85%8D%E7%BD%AE%E9%A1%B9)。

---

Q: 可否自定义 properties 文件的位置或日志文件的位置吗？

A: 后续版本会进行相关支持。

# Sentinel Core

# Dashboard 相关

# 动态规则数据源（DataSource）

# 其它

---

Q: 我的服务是基于 Spring Boot 和 Dubbo 编写的，Sentinel 有相应的适配吗？

A: 当然啦，Sentinel 针对常用框架和库进行了适配，包括 Web Servlet、Dubbo、Spring Boot / Spring Cloud、gRPC 等，可以参见 [主流框架的适配](https://github.com/alibaba/Sentinel/wiki/%E4%B8%BB%E6%B5%81%E6%A1%86%E6%9E%B6%E7%9A%84%E9%80%82%E9%85%8D)。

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

Q: 在控制台配置的规则存在哪里？为什么应用重启规则就消失了？

A: 在控制台配置的规则是存在内存里面的，没有进行持久化。可以参考 [动态规则文档](https://github.com/alibaba/Sentinel/wiki/%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%99%E6%89%A9%E5%B1%95) 持久化存储规则。

---

Q: 我在客户端处配置了动态规则数据源（如基于 ZooKeeper / Nacos / Apollo 的数据源），然后在控制台处向客户端推送了规则，但是规则并没有写入到对应的数据源中？

A: 对于配置中心类型的数据源（如 ZooKeeper），我们推荐在推送规则时直接推送至配置中心，然后配置中心再自动推送至所有的客户端（即 `Dashboard -> Config Center -> Sentinel Client`），**目前需要自行改造控制台**。对于本地类型的数据源（如文件），则可以向 Handler 注册写入数据源，在推送规则时会一并推送至本地数据源中。

---

Q: 编译打包的时候 Maven 报错？

A: 请将 Maven 版本升级至较新版本（3.5.x）再进行构建。

---

Q: 客户端成功接入控制台后，控制台配置规则准确无误，但是客户端收不到规则或者报错？比如配置的规则 resourceName 正确但却报 resourceName 为空的错误？

A: 排查客户端是否使用了低版本的 fastjson，建议使用和 Sentinel 相关组件一致版本的 fastjson。