[AHAS Sentinel 控制台](https://ahas.console.aliyun.com/) 是 Sentinel 控制台的阿里云上版本，提供企业级的控制台服务，包括：

- 可靠的实时监控和历史秒级监控数据查询
- 热力图概览，可以快速定位不稳定的机器
- 动态规则管理/推送，无需自行配置外部数据源
- 实时请求链路查看

若您已是 Sentinel 用户并接入了 [开源 Sentinel 控制台](https://github.com/alibaba/Sentinel/wiki/%E6%8E%A7%E5%88%B6%E5%8F%B0)，您只需替换一下依赖即可快速接入到 AHAS Sentinel 控制台。同样您也可以快速从云上控制台切换到开源控制台。

本文将指引您通过简单几步快速在开源版本 Sentinel 控制台 和 AHAS Sentinel 控制台之间进行切换。

> 注意：若要使用阿里云 AHAS Sentinel 控制台，您需要有阿里云账号。

## 1. 引入 Sentinel 相关依赖

如果您的应用使用了 Maven，则在 `pom.xml` 文件中加入以下依赖即可：

```xml
<dependency>
    <groupId>com.alibaba.csp</groupId>
    <artifactId>ahas-sentinel-client</artifactId>
    <version>1.4.0</version>
</dependency>
```

`ahas-sentinel-client` 中会包含 `sentinel-core` 等必要依赖，以及连接 AHAS Sentinel 控制台所需模块。

若您之前接入了开源 Sentinel 控制台，则需要将相关的通信依赖（如 `sentinel-transport-simple-http` 或 `sentinel-transport-netty-http`）替换成此依赖，否则将无法正确连接 AHAS Sentinel 控制台。若希望从 AHAS Sentinel 控制台切换到开源 Sentinel 控制台，只需要将依赖替换回来，修改一下启动参数即可。

> **注意**：ahas-sentinel-client 1.3.x 仅兼容 Sentinel 1.6.0 及以上版本；ahas-sentinel-client 1.2.x 仅兼容 Sentinel 1.5.x 版本。

如果您未使用依赖管理工具，请到 [Maven Center Repository](https://mvnrepository.com/artifact/com.alibaba.csp/ahas-sentinel-client) 直接下载 JAR 包，然后将其添加到 classpath 下即可。

## 2. 开通 AHAS 限流降级

引入依赖后，您需要到[阿里云控制台](https://ahas.console.aliyun.com/)开通 AHAS 功能。可以根据 [开通 AHAS 文档](https://help.aliyun.com/document_detail/90323.html) 和 [流控降级 Demo 快速入门](https://help.aliyun.com/document_detail/101410.html) 里面的指引进行开通。

> 注意：若您的应用运行在阿里云 ECS 环境，可以在左上角选择对应的 Region。若运行在其它环境或本地，可以在左上角选择 **公网** 环境。

## 3. 获取启动参数

开通后您可以点击左侧侧边栏的 **流控降级**，进入 Sentinel 控制台应用总览页面。在页面右上角，单击添加应用，选择 SDK 接入页签，到 **配置启动参数** 页签拿到需要的启动参数（详情请参考 [SDK 接入文档](https://help.aliyun.com/document_detail/101088.html)），类似于：

```bash
-Dproject.name=AppName -Dahas.license=<License>
```

其中 `project.name` 代表应用名（会显示在控制台），`ahas.license` 代表自己的授权 license。

## 4. 启动应用

接下来我们就可以在本地启动应用了，启动应用时需要加上拿到的启动参数。当应用开始运行后，我们刷新一下控制台页面，就可以在控制台上看到我们的应用了：

![app-overview-ahas-sentinel](https://user-images.githubusercontent.com/9434884/60946743-8b6dfc00-a321-11e9-9801-02255b516408.png)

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

**监控详情页面**展现当前应用中的所有资源的实时监控数据，同时针对每个资源可以查看 30 分钟之内的历史数据。

![AHAS Sentinel Dashboard](https://user-images.githubusercontent.com/9434884/50573511-4d42cd80-0e10-11e9-9f4a-496bfe4b8fcf.png)

操作指南可以参考 [监控详情文档](https://help.aliyun.com/document_detail/97578.html#h2-u76D1u63A7u8BE6u60C52)。

### 4.2 请求链路

**请求链路页面**会展示某个应用在单台机器（实例）上的所有资源以及实时的调用数据。共有两种视图：

- 平铺视图：不区分调用链路关系，平铺展示资源的运行情况。
- 树状视图：根据资源的调用链路关系，展示树状结构。

操作指南可以参考 [请求链路文档](https://help.aliyun.com/document_detail/97578.html#h2-u8BF7u6C42u94FEu8DEF3)。

> 注： 只有当应用中的资源有访问量时，才会显示在请求链路页面。

![image](https://aliware-images.oss-cn-hangzhou.aliyuncs.com/ahas/sc_request_links.png)

### 4.3 机器列表

**机器列表页面**会展示您的某个应用接入 AHAS Sentinel 控制台的所有实例。当一段时间没有向 AHAS Sentinel 控制台发送心跳时，此实例会自动被标记为失联状态。

![image](https://aliware-images.oss-cn-hangzhou.aliyuncs.com/ahas/page_instance_list.png)

### 4.4 规则管理

AHAS Sentinel 控制台同时提供完善的动态规则管理以及推送的功能。您无需再配置动态规则源，只需引入 `ahas-sentinel-client` 依赖即可自动接入云上的配置中心，无需自己配置。

规则管理包括几种规则的页面：[流控规则](https://help.aliyun.com/document_detail/101077.html)、[降级规则](https://help.aliyun.com/document_detail/101078.html)、[系统保护规则](https://help.aliyun.com/document_detail/101079.html)。您可以在页面查看、管理规则：

![image](https://user-images.githubusercontent.com/9434884/50578330-b871bb80-0e73-11e9-9557-829499bbcd40.png)

同时您也可以新建/编辑规则，变更后的规则会自动推送到应用端：

![image](https://user-images.githubusercontent.com/9434884/50578332-bc054280-0e73-11e9-8439-bd73c8f07b48.png)