此处会列出关于 Sentinel 的常见问题以及相应的注意事项和解决方案。

Q: 我的服务是基于 Spring Boot 和 Dubbo 编写的，Sentinel 有相应的适配吗？

A: 当然啦，Sentinel 针对常用框架和库进行了适配，包括 Web Servlet、Dubbo、Spring Boot / Spring Cloud、gRPC 等，可以参见 [主流框架的适配](https://github.com/alibaba/Sentinel/wiki/%E4%B8%BB%E6%B5%81%E6%A1%86%E6%9E%B6%E7%9A%84%E9%80%82%E9%85%8D)。

Q: 已经引入了适配模块（比如 `sentinel-dubbo-adapter`），然而在 Sentinel 控制台上没有找到我的应用？

A: 请确保对应的依赖和参数配置正确。接入控制台需要上报的客户端依赖，如 `sentinel-transport-simple-http`，**不引入相关依赖则无法将相关信息上报到控制台**。参数配置详情请参考 [Sentinel 控制台文档](https://github.com/alibaba/Sentinel/wiki/%E6%8E%A7%E5%88%B6%E5%8F%B0)。

Q: 在控制台配置的规则存在哪里？为什么应用重启规则就消失了？

A: 在控制台配置的规则是存在内存里面的，没有进行持久化。可以参考 [动态规则文档](https://github.com/alibaba/Sentinel/wiki/%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%99%E6%89%A9%E5%B1%95) 持久化存储规则。

Q: 我在客户端处配置了动态规则数据源（如基于 ZooKeeper / Nacos / Apollo 的数据源），然后在控制台处向客户端推送了规则，但是规则并没有写入到对应的数据源中？

A: 对于配置中心类型的数据源（如 ZooKeeper），我们推荐在推送规则时直接推送至配置中心，然后配置中心再自动推送至所有的客户端（即 `Dashboard -> Config Center -> Sentinel Client`），**目前需要自行改造控制台**。对于本地类型的数据源（如文件），则可以向 Handler 注册写入数据源，在推送规则时会一并推送至本地数据源中。

Q: 编译打包的时候 Maven 报错？

A: 请将 Maven 版本升级至较新版本（3.5.x）再进行构建。

Q: 客户端成功接入控制台后，控制台配置规则准确无误，但是客户端收不到规则或者报错？比如配置的规则 resourceName 正确但却报 resourceName 为空的错误？

A: 排查客户端是否使用了低版本的 fastjson，建议使用和 Sentinel 相关组件一致版本的 fastjson。