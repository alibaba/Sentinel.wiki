## 引言

Sentinel核心库目前已可用于生产环境，目前除了阿里以外，也有多家企业在生产环境中使用它们。

生产环境的Sentinel Dashboard, 需要具备下面几个特性:

- **[规则管理及推送](#规则管理及推送)**，集中管理和推送规则。Sentinel-core提供API,扩展点，来接收信息。开发者需要跟据自己的环境，选取一个可靠的推送规则方式；同时，规则最好在控制台中集中管理。
- **[监控](#监控)**，支持可靠、快速的实时监控和历史监控数据查询。sentinel-core记录秒级的资源运行情况，并且提供API来拉取资源运行信息。当机器大于1台以上的时候，可以通过dashboard来拉取，聚合，并且存储这些信息。这个时候，Dashboard需要有一个存储媒介，来存储历史运行情况
- **鉴权**，区分用户角色，来进行操作。生产环境下的权限控制是非常重要的，理论上只有管理员等高级用户才有权限去修改应用的规则。

由于开发者有各自不一样的环境和需求，我们会对这三大块在这里给出建议以及[最佳实践](#最佳实践)。依循自己的需求，生产环境，选择最适合自己的方式。

## 规则管理及推送

Sentinel 的 [动态规则数据源](https://github.com/alibaba/Sentinel/wiki/%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%99%E6%89%A9%E5%B1%95) 用于从中读取及写入规则。从 0.2.0 版本开始，Sentinel 将动态规则数据源分为两种类型：读数据源（`ReadableDataSource`）和写数据源（`WritableDataSource`）：

- 读数据源仅负责监听或轮询读取远程存储的变更。
- 写数据源仅负责将规则变更写入到规则源中。

其中读数据源常见的实现方式有:

- pull 模式：客户端主动向某个规则管理中心定期轮询拉取规则，这个规则中心可以是 RDBMS、文件 等。这样做的方式是简单，缺点是可能无法及时获取变更，拉取过于频繁也可能会有性能问题。
- **push 模式**：规则中心统一推送，客户端通过注册监听器的方式时刻监听变化，比如使用 Nacos、Zookeeper 等配置中心。这种方式有更好的实时性和一致性保证。**生产环境下一般采用 push 模式的数据源。**

在实际的场景中，不同的存储类型对应的数据源类型也不同。对于 push 模式的数据源，一般不支持写入；而 pull 模式的数据源则是可写的。

| 推送模式| 说明| 优点|缺点|
| :--- | :----: | :---- |:---- |
|[原始情况](#原始情况)| API 将规则推送至客户端并直接更新到内存中|简单，无任何依赖|不保证一致性；规则保存在内存中，重启即消失。严重不建议用于生产环境|
|[Pull模式](#Pull模式)| 实现扩展，并且客户端主动轮询规则|简单，无任何依赖；规则持久化|不保证一致性；实时性不保证|
|[Push模式](#Push模式)| 由第三方数据源来推送规则|规则持久化；一致性；快速|引入依赖|

下面我们分别来分析一下它们结合 Sentinel 控制台的使用场景，以及相应的需要改造的点。

#### 原始情况

我们提供的Dashboard的推送规则方式是通过 API 将规则推送至客户端并直接更新到内存中：

![Original push rules from Sentinel Dashboard](https://cdn.nlark.com/lark/0/2018/png/47688/1536660296273-4f440bba-5b9e-4205-9402-fb6083b66912.png) 

这种做法的好处是简单，无依赖；坏处是应用重启规则就会消失，仅用于简单测试，不能用于生产环境。

#### Pull模式

pull 模式的数据源（如本地文件、RDBMS 等）一般是可写入的。使用时需要在客户端注册数据源：将对应的读数据源注册至对应的 RuleManager，将写数据源注册至 transport 的 `WritableDataSourceRegistry` 中。以本地文件数据源为例：

```java
public class FileDataSourceInit implements InitFunc {

    @Override
    public void init() throws Exception {
        String flowRulePath = "xxx";

        ReadableDataSource<String, List<FlowRule>> ds = new FileRefreshableDataSource<>(
            flowRulePath, source -> JSON.parseObject(source, new TypeReference<List<FlowRule>>() {})
        );
        // 将可读数据源注册至 FlowRuleManager.
        FlowRuleManager.register2Property(ds.getProperty());

        WritableDataSource<List<FlowRule>> wds = new FileWritableDataSource<>(flowRulePath, this::encodeJson);
        // 将可写数据源注册至 transport 模块的 WritableDataSourceRegistry 中.
        // 这样收到控制台推送的规则时，Sentinel 会先更新到内存，然后将规则写入到文件中.
        WritableDataSourceRegistry.registerFlowDataSource(wds);
    }

    private <T> String encodeJson(T t) {
        return JSON.toJSONString(t);
    }
}
```

本地文件数据源会定时轮询文件的变更，读取规则。这样我们既可以在应用本地直接修改文件来更新规则，也可以通过 Sentinel 控制台推送规则。以本地文件数据源为例，推送过程如下图所示：

![Push rules from Sentinel Dashboard to local file](https://cdn.nlark.com/lark/0/2018/png/47688/1536660311826-addf4ff6-9fc9-4586-ba8b-4caf3a91457d.png) 

首先 Sentinel 控制台通过 API 将规则推送至客户端并更新到内存中，接着注册的写数据源会将新的规则保存到本地的文件中。使用 pull 模式的数据源时一般不需要对 Sentinel 控制台进行改造。

这种实现方法**好处是简单，不引入新的依赖，坏处是无法保证监控数据的一致性**

#### Push模式

生产环境下一般更常用的是 push 模式的数据源。对于 push 模式的数据源,如远程配置中心(ZK,Nacos,Apollo等等)，推送的操作不应由 Sentinel 客户端进行，而应该经控制台统一进行管理，直接进行推送，数据源仅负责获取配置中心推送的配置并更新到本地。因此推送规则正确做法应该是 **配置中心控制台/Sentinel 控制台 → 配置中心 → Sentinel 数据源 → Sentinel**，而不是经 Sentinel 数据源推送至配置中心。这样的流程就非常清晰了：

![Remote push rules to config center](https://cdn.nlark.com/lark/0/2018/png/47688/1536660393347-c5bc2ad6-0d00-4871-8b9b-388f437611ef.png) 

我们提供了ZK, Apollo,Nacos等的继承例子，以ZK为例子，如果要使用第三方的配置中心作为配置管理，您需要做下面的几件事情:
1. 实现一个公共的 ZooKeeper 客户端用于推送规则，在 Sentinel 控制台配置项中需要指定 ZooKeeper 的地址，启动时即创建 ZooKeeper Client。
2. 我们需要针对每个应用（appName），每种规则设置不同的 path（可随时修改）；或者约定大于配置（如 path 的模式统一为 `/sentinel_rules/{appName}/{ruleType}`，e.g. `sentinel_rules/appA/flowRule`）。
3. 规则配置页需要进行相应的改造，直接针对**应用维度**进行规则配置；修改同个应用多个资源的规则时可以批量进行推送，也可以分别推送。Sentinel 控制台将规则缓存在内存中（如 `InMemFlowRuleStore`），可以对其进行改造使其支持应用维度的规则缓存（key 为 appName），每次添加/修改/删除规则都先更新内存中的规则缓存，然后需要推送的时候从规则缓存中获取全量规则，然后通过上面实现的 Client 将规则推送到 ZooKeeper 即可。
4. 应用客户端需要注册对应的读数据源以监听变更，可以参考 [相关文档](https://github.com/alibaba/Sentinel/wiki/%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%99%E6%89%A9%E5%B1%95)。

从 Sentinel 1.4.0 开始，Sentinel 控制台提供 `DynamicRulePublisher` 和 `DynamicRuleProvider` 接口用于实现应用维度的规则推送和拉取，并提供了相关的示例。

## 监控

Sentinel core 会记录资源访问的秒级数据（若没有访问则不进行记录）并保存在本地日志中，具体格式请见 [秒级监控日志文档](https://github.com/alibaba/Sentinel/wiki/%E6%97%A5%E5%BF%97#%E7%A7%92%E7%BA%A7%E7%9B%91%E6%8E%A7%E6%97%A5%E5%BF%97)。Sentinel 控制台可以通过[Sentinel 客户端预留的 API](https://github.com/alibaba/Sentinel/wiki/%E5%AE%9E%E6%97%B6%E7%9B%91%E6%8E%A7#%E5%AE%9E%E6%97%B6%E6%9F%A5%E8%AF%A2) 从秒级监控日志中拉取监控数据，并进行聚合。

目前 Sentinel 控制台中监控数据聚合后直接存在内存中，未进行持久化，且仅保留最近 5 分钟的监控数据。若需要监控数据持久化的功能，可以自行扩展实现 `MetricsRepository` 接口（0.2.0 版本），然后注册成 Spring Bean 并在相应位置通过 `@Qualifier` 注解指定对应的 bean name 即可。`MetricsRepository` 接口定义了以下功能：

- `save` 与 `saveAll`：存储对应的监控数据
- `queryByAppAndResourceBetween`：查询某段时间内的某个应用的某个资源的监控数据
- `listResourcesOfApp`：查询某个应用下的所有资源

其中默认的监控数据类型为 `MetricEntity`，包含应用名称、时间戳、资源名称、异常数、请求通过数、请求 block 数、平均响应时间等信息。

同时用户可以自行进行扩展，适配 Grafana 等可视化平台，以便将监控数据更好地进行可视化。 

对于监控数据的存储，用户需要根据自己的存储精度，来考虑如何存储这些监控数据。

## 最佳实践

我们提供了一个Demo,这个版本目前部署在阿里云上。通过这个版本，开发者可以看到一个完整的生产环境的控制台的功能全集。它主要包括:
* 可靠的实时监控和历史监控数据查询: 该Demo将会示范Sentinel的监控能做成什么样子，请参考“监控”以及“簇点链路”模块
* 动态规则管理/推送:该Demo将会示范如何做一个合理的push结构的实现，请参考“规则”模块
* 机器列表:如何利用Sentinel-core上报的机器信息进行管理，请参考“机器列表”模块
* 鉴权:由于这个模块太过个性化，所以请开发者自行定义

使用这个Demo,您需要申请阿里云的帐号（免费），下载一个JAR包。这个JAR包主要包含sentinel-core，第三方配置软件ACM以及阿里云控制台的认证功能，认证功能保证您的机器信息等只能被您自己看到，别人无法看到。如果您不想使用这个Demo,停止并删除这个JAR包即可。这个JAR包在运行的时候不会在您的机器上留下任何的记录。

该Demo是采用了Push模式，通过第三方配置软件ACM,将规则推送到您的机器；并且通过sentinel-core提供的API,拉取Sentinel资源信息。

(https://github.com/alibaba/Sentinel/wiki/AHAS-Sentinel-%E6%8E%A7%E5%88%B6%E5%8F%B0)
## 其它
[Awesome Sentinel](https://github.com/alibaba/sentinel-awesome) 里记录非常多的社区用户的一些扩展和解决方案，也欢迎大家将一些比较好的扩展实现添加进来。