[集群限流](https://github.com/alibaba/Sentinel/wiki/集群流控) 是保障服务稳定性的利器，然而使用 Sentinel 集群限流需要对动态数据源进行相关配置，增加了使用成本。为了大家更好地理解集群流控的使用，我们提供了云上版本的 Sentinel 集群限流控制台示例。只需要简单的几步即可快速接入 AHAS Sentinel 集群限流控制台，无需手动配置动态数据源。

> 注：本示例位于云上环境，需要使用阿里云账号登录。

## 1. 引入依赖

我们只需要在 Maven 中引入以下依赖：

```xml
<dependency>
  <groupId>com.alibaba.csp</groupId>
  <artifactId>ahas-sentinel-client</artifactId>
  <version>1.3.5</version>
</dependency>
```

`ahas-sentinel-client` 中会包含 `sentinel-core` 以及集群限流等必要依赖（基于 Sentinel 1.6.1 版本），以及连接 AHAS Sentinel 控制台所需模块（鉴权、通信、动态数据源等）。

> **注意**：ahas-sentinel-client 1.3.x 仅兼容 Sentinel 1.6.0 及以上版本；ahas-sentinel-client 1.2.x 仅兼容 Sentinel 1.5.0 及以上版本；ahas-sentinel-client 1.1.x 仅兼容 Sentinel 1.4.1 和 1.4.2 版本。

若之前接入了开源 Sentinel 控制台，则需要将相关的通信依赖（如 `sentinel-transport-simple-http` 或 `sentinel-transport-netty-http`）替换成此依赖。若希望从 AHAS Sentinel 控制台切换到开源 Sentinel 控制台，只需要将依赖替换回来，修改一下启动参数即可。

## 2. 开通 AHAS，获取启动参数

引入依赖后，我们需要到 [阿里云控制台](https://ahas.console.aliyun.com/) 开通 AHAS 功能（不收费）。可以根据 [开通 AHAS 文档](https://help.aliyun.com/document_detail/90323.html) 和 [流控降级 Demo 快速入门](https://help.aliyun.com/document_detail/101410.html) 里面的指引进行开通。注意若应用运行在非阿里云 ECS 环境或本地，需要在左上角选择切换 **公网** 环境。

开通后我们可以点击左侧侧边栏的 **流控降级**，进入 Sentinel 控制台应用总览页面。在页面右上角，单击 **应用接入**，选择 Java SDK 接入页签，到 **配置启动参数** 页签拿到需要的启动参数（详情请参考 [SDK 接入文档](https://help.aliyun.com/document_detail/101088.html)），类似于：

```bash
-Dproject.name=AppName -Dahas.license=<License>
```

其中 `project.name` 代表应用名（会显示在控制台），`ahas.license` 代表自己的授权 license。

> 注意：若应用运行在非阿里云 ECS 环境或本地，需要在左上角切换到 **公网** 环境。

详细接入步骤可以参考 [AHAS Sentinel 控制台文档](https://github.com/alibaba/Sentinel/wiki/AHAS-Sentinel-%E6%8E%A7%E5%88%B6%E5%8F%B0)。

## 3. 启动应用实例

接下来我们就可以在本地启动应用了，启动应用时需要加上拿到的启动参数。若要在本地体验集群限流功能，需要在本机启动多个应用实例，并额外添加 `-Dcsp.sentinel.log.use.pid=true` 参数。启动之后，我们就可以在对应应用的机器列表页面看到接入的机器了：

![image](https://user-images.githubusercontent.com/9434884/51729893-732a5d80-20b0-11e9-8cf1-d93d0ee14beb.png)

## 4. 分配 Token Server

> 注：本示例中 Token Server 模式为嵌入模式。

我们需要通过特定的 URL 来进入 AHAS 集群流控 Demo 页面（其中 appName 为我们的应用名）：

https://ahas.console.aliyun.com/#/SystemGuardClusterServerPage?appName=web-demo&regionId=public&_k=f9zjb1

然后我们就进入到了集群流控 Token Server 列表页面。

![image](https://user-images.githubusercontent.com/9434884/51729909-85a49700-20b0-11e9-8303-d8c1ced6594a.png)

我们可以点击右上角的 **新增 Token Server** 按钮来新增 Token Server 并执行分配：

![image](https://user-images.githubusercontent.com/9434884/51729929-95bc7680-20b0-11e9-9c53-c0f3d4508188.png)

我们首先需要在新增 Token Server 对话框内选择一台 Token Server，并配置该 Token Server 的端口以及最大的 QPS 配额（用于限制资源使用，防止嵌入模式下影响应用本身）。接下来我们就在下面的选择框中为该 Token Server 分配 Token Client。选择完成后点击“保存”按钮保存分配。

保存成功后，我们就能在 Token Server 列表页面看到刚刚分配的 Token Server 了：

![image](https://user-images.githubusercontent.com/9434884/51729947-aec52780-20b0-11e9-8c7e-b03523837c6f.png)

点击左侧的下拉按钮，可以看到该 Token Server 和所管理的 Token Client 的实时信息：

![image](https://user-images.githubusercontent.com/9434884/51729961-bab0e980-20b0-11e9-9bf0-607cdfc49967.png)

## 5. 配置规则，查看效果

接下来我们去流控规则页面给我们的应用配置流控规则。先对某个资源配置非集群规则，QPS 阈值设置为 10：

![image](https://user-images.githubusercontent.com/9434884/51730003-d74d2180-20b0-11e9-87f2-1f22509a228d.png)

然后持续请求两台机器，可以在监控页面看到总 QPS 为 20（每个单机 QPS 各为 10）：

![image](https://user-images.githubusercontent.com/9434884/51730008-dcaa6c00-20b0-11e9-8443-bf73e0cb3b3e.png)

接下来我们编辑刚才新建的规则，打开集群模式，阈值模式选择“总体阈值”，保存规则：

![image](https://user-images.githubusercontent.com/9434884/51730019-e633d400-20b0-11e9-8d84-cf9b5eb19377.png)

等待一段时间，可以在监控页面看到资源的总 QPS 被限到了 10：

![image](https://user-images.githubusercontent.com/9434884/51729975-c7cdd880-20b0-11e9-832e-7befa430d107.png)

有关 Sentinel 集群流控的更多特性和用法，可以参考 [Sentinel 集群流控文档](https://github.com/alibaba/Sentinel/wiki/集群流控)。我们同时提供了嵌入模式下应用配置集群流控配置源的 Demo，可以参考：[sentinel-demo-cluster-embedded](https://github.com/alibaba/Sentinel/wiki/%E9%9B%86%E7%BE%A4%E6%B5%81%E6%8E%A7#%E7%A4%BA%E4%BE%8B)。