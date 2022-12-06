[MSE Sentinel (AHAS Sentinel)](https://www.aliyun.com/product/aliware/mse?spm=sentinel-github.wiki.0.0.0) 是 Sentinel 的阿里云上版本，提供[企业级的流量治理与自愈服务](https://help.aliyun.com/document_detail/421940.html?spm=sentinel-github.wiki.0.0.0)，包括：

- 可靠的实时监控和历史秒级监控数据查询，包含 QPS、RT、load、CPU 使用率等指标，支持按照调用类型分类，支持同比/环比展示
- 热力图概览，可以快速定位不稳定的机器
- 动态规则管理/推送，无需自行配置外部数据源
- 告警中心（触发流控、CPU 利用率高等事件）
- Web/RPC/慢 SQL 场景化防护
- [全自动托管、高可用的集群流量控制](https://help.aliyun.com/document_detail/174871.html?spm=sentinel-github.wiki.0.0.0)
- [针对 Istio/Envoy 集群的 Mesh 高可用防护](https://help.aliyun.com/document_detail/179263.html?spm=sentinel-github.wiki.0.0.0)
- [Nginx/Ingress 高可用防护](https://help.aliyun.com/document_detail/383434.html?spm=sentinel-github.wiki.0.0.0)

若您已是 Sentinel 用户并接入了 [开源 Sentinel 控制台](https://github.com/alibaba/Sentinel/wiki/%E6%8E%A7%E5%88%B6%E5%8F%B0)，您只需替换一下依赖即可快速接入到 AHAS Sentinel 控制台。同样您也可以快速从云上控制台切换到开源控制台。

本文将指引您通过简单几步快速在开源版本 Sentinel 控制台 和 AHAS Sentinel 控制台之间进行切换。

> 注意：若要使用阿里云 AHAS Sentinel 控制台，您需要有阿里云账号。

## 1. 引入 Sentinel 相关依赖

**HOT**: 推荐采用 [Java Agent 方式](https://help.aliyun.com/document_detail/102506.html?spm=sentinel-github.wiki.0.0.0)快速、无侵入将应用接入到 AHAS 流量防护。最新 (1.9.1+) 版本 agent 兼容部分版本 Spring Cloud Alibaba Sentinel，可直接挂载 agent 接入，无需剔除相关依赖。

如果您的应用使用了 Maven，则在 `pom.xml` 文件中加入以下依赖即可：

```xml
<dependency>
    <groupId>com.alibaba.csp</groupId>
    <artifactId>ahas-sentinel-client</artifactId>
    <version>1.11.4</version>
</dependency>
```

`ahas-sentinel-client` 中会包含 `sentinel-core` 等必要依赖，以及连接 AHAS Sentinel 控制台所需通信模块。

若您之前接入了开源 Sentinel 控制台，则需要将相关的依赖去除后替换成此依赖，否则将无法正确连接 AHAS Sentinel 控制台。若希望从 AHAS Sentinel 控制台切换到开源 Sentinel 控制台，只需要将依赖替换回来，修改一下启动参数即可。

> **注意**：从 AHAS Sentinel Client 1.4.1 开始，AHAS SDK 依赖和开源 Sentinel 依赖**不再支持同时引用**。AHAS Sentinel Client 1.4.0 版本兼容 Sentinel 1.6.3 版本。

如果您未使用依赖管理工具，请到 [Maven Center Repository](https://mvnrepository.com/artifact/com.alibaba.csp/ahas-sentinel-client) 直接下载 JAR 包，然后将其添加到 classpath 下即可。

## 2. 开通 AHAS 高可用防护

引入依赖后，您需要到 [阿里云控制台](https://ahas.console.aliyun.com/) 开通 AHAS 功能。可以根据 [开通 AHAS 文档](https://help.aliyun.com/document_detail/90323.html) 和 [流控降级 Demo 快速入门](https://help.aliyun.com/document_detail/101410.html?spm=sentinel-github.wiki.0.0.0) 里面的指引进行开通。

> 注意：若您的应用运行在阿里云 ECS 环境，可以在左上角选择对应的 Region。若运行在其它环境或本地，可以在左上角选择 **公网** 环境。

## 3. 获取启动参数

开通后您可以点击左侧侧边栏的 **应用防护**，进入 Sentinel 控制台应用总览页面。在页面右上角，单击“新应用接入”按钮，选择 Java SDK 接入页签，到 **配置启动参数** 页签拿到需要的启动参数（详情请参考 [SDK 接入文档](https://help.aliyun.com/document_detail/101088.html?spm=sentinel-github.wiki.0.0.0)），类似于：

```bash
-Dproject.name=AppName -Dahas.license=<License>
```

其中 `project.name` 代表应用名（会显示在控制台），`ahas.license` 代表自己的授权 license（阿里云 region 环境不需要）。

## 4. 启动应用

接下来我们就可以在本地启动应用了，启动应用时需要加上拿到的启动参数。当应用开始运行后，我们刷新一下控制台页面，就可以在控制台上看到我们的应用了：

![app-overview-ahas-sentinel](https://user-images.githubusercontent.com/9434884/90383206-674b2580-e0b2-11ea-83ca-d3e4934a8c6d.png)

若没有在控制台上找到应用，请排查：

- 确保选择了正确的 region（在本地运行或在非阿里云环境运行，要在左上角选择**公网**环境）
- 确保引入了相应的依赖，并进行了正确的配置
- 确保应用资源有访问量

点击我们的应用卡片，我们就进入到了应用的监控详情页。AHAS Sentinel 控制台的布局和开源 Sentinel 控制台类似，共分为几大块：

- 监控详情（实时监控）
- 请求链路（簇点链路）
- 流控规则
- 降级规则
- 系统规则
- 机器列表

### 4.1 实时监控

#### 4.1.1 应用概览

应用概览页面展示了应用的限流指标详情、QPS 热力图、集群的平均 CPU 和负载，以及 TOP 形式的请求、流控、响应时间、异常等信息。

![AHAS Sentinel Dashboard](https://user-images.githubusercontent.com/9434884/143542137-9e6b4a5a-1fed-45f1-b415-790f6973cc58.png)

详情可以参考 [应用概览文档](https://help.aliyun.com/document_detail/97578.html?spm=sentinel-github.wiki.0.0.0)。

#### 4.1.2 监控详情

**监控详情页面** 展现当前应用中的所有资源的实时监控数据，同时针对机器和资源维度查看历史数据。

![image](https://user-images.githubusercontent.com/9434884/143542293-540d3211-01c6-4a4f-a0b1-16b1568c0a8f.png)

操作指南可以参考 [监控详情文档](https://help.aliyun.com/document_detail/132043.html?spm=sentinel-github.wiki.0.0.0)。

### 4.2 请求链路

**请求链路页面**会展示某个应用在单台机器（实例）上的所有资源以及实时的调用数据。共有两种视图：

- 平铺视图：不区分调用链路关系，平铺展示资源的运行情况。
- 树状视图：根据资源的调用链路关系，展示树状结构。

操作指南可以参考 [请求链路文档](https://help.aliyun.com/document_detail/97578.html#h2-u8BF7u6C42u94FEu8DEF3)。

> 注： 只有当应用中的资源有访问量时，才会显示在请求链路页面。

![image](https://user-images.githubusercontent.com/9434884/105811243-4aaf0400-5fe7-11eb-8327-e39886ecc0f9.png)

### 4.3 机器列表

**机器列表页面**会展示您的某个应用接入 AHAS Sentinel 控制台的所有实例。当一段时间没有向 AHAS Sentinel 控制台发送心跳时，此实例会自动被标记为失联状态。

![image](https://user-images.githubusercontent.com/9434884/70971365-c39d1600-20db-11ea-9ddc-ec19ae9be40e.png)

### 4.4 规则管理

![image](https://user-images.githubusercontent.com/9434884/143542413-c6fcaa27-5929-4232-bb0c-1ccf44791dd4.png)

AHAS 控制台同时提供完善的动态规则管理以及推送的功能。您无需再配置动态规则源，只需引入 `ahas-sentinel-client` 依赖即可自动接入云上的配置中心，无需自己配置。

规则管理包括几种规则的页面：[流控规则](https://help.aliyun.com/document_detail/421958.html?spm=sentinel-github.wiki.0.0.0)、[熔断规则](https://help.aliyun.com/document_detail/101078.html)、[主动降级规则](https://help.aliyun.com/document_detail/201862.html)、[系统自适应保护规则](https://help.aliyun.com/document_detail/101079.html)、[热点防护规则](https://help.aliyun.com/document_detail/147896.html)、[自动重试规则](https://help.aliyun.com/document_detail/194976.html)。您可以在页面查看、管理规则：

![image](https://user-images.githubusercontent.com/9434884/105811089-0b80b300-5fe7-11eb-810c-6faafd78fd24.png)

同时您也可以新建/编辑规则，变更后的规则会自动推送到应用端：

![image](https://user-images.githubusercontent.com/9434884/88635602-6e51ca00-d0ea-11ea-870b-f2b5e153b1a1.png)