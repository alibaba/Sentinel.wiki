Sentinel 提供了一个 [Envoy Global Rate Limiting gRPC Service](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting#arch-overview-rate-limit) 的实现 [`sentinel-cluster-server-envoy-rls`](https://github.com/alibaba/Sentinel/tree/master/sentinel-cluster/sentinel-cluster-server-envoy-rls)，借助集群限流 token server 来为 Envoy 服务网格提供集群流量控制的能力。

The RLS token server provides support for both Envoy RLS v2 and v3 API.

> Note: You can refer to [here](https://github.com/alibaba/Sentinel/tree/master/sentinel-cluster/sentinel-cluster-server-envoy-rls) for the English version.

<img src="https://user-images.githubusercontent.com/9434884/68639837-d2266980-0540-11ea-8997-05084e2e47bb.png" alt="Envoy RLS Sentinel overview" height="75%" width="75%">

## 构建

若要构建可执行的 jar 包，可以在模块目录下执行：

```java
mvn clean package -P prod
```

我们也提供了预构建好的 jar 包，可以在 [release 页面](https://github.com/alibaba/Sentinel/releases)下载。

## 示例

- [Kubernetes 示例](https://github.com/alibaba/Sentinel/tree/master/sentinel-cluster/sentinel-cluster-server-envoy-rls/sample/k8s)

## 配置项

配置项列表：

| 配置项 (环境变量) | 配置项 (JVM 参数) | 描述 | 默认值 | 是否必须 |
|--------|--------|--------|--------|--------|
| `SENTINEL_RLS_GRPC_PORT` | `csp.sentinel.grpc.server.port` | RLS gRPC 端口 | **10240** | false |
| `SENTINEL_RLS_RULE_FILE_PATH` | `csp.sentinel.rls.rule.file` | RLS 规则 yaml 文件的路径 | - | **true** |
| `SENTINEL_RLS_ACCESS_LOG` | - | 是否开启 access log（`on` 代表开启，会打印到控制台） | off | false |