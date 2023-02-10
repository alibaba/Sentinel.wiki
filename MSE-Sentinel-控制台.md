[MSE Sentinel (AHAS Sentinel)](https://www.aliyun.com/product/aliware/mse?spm=sentinel-github.wiki.0.0.0) 是 Sentinel 的阿里云上版本，提供[企业级的流量治理与自愈服务](https://help.aliyun.com/document_detail/421940.html?spm=sentinel-github.wiki.0.0.0)，包括：

- 可靠的实时监控和历史秒级监控数据查询，包含 QPS、RT、load、CPU 使用率等指标，支持按照调用类型分类，支持同比/环比展示
- 热力图概览，可以快速定位不稳定的机器
- 动态规则管理/推送，无需自行配置外部数据源
- 告警中心（触发流控、CPU 利用率高等事件）
- [慢 SQL 场景化防护](https://help.aliyun.com/document_detail/446706.html?spm=sentinel-github.wiki.0.0.0)
- [全自动托管、高可用的集群流量控制](https://help.aliyun.com/document_detail/174871.html?spm=sentinel-github.wiki.0.0.0)
- [Nginx/Ingress 高可用防护](https://help.aliyun.com/document_detail/383434.html?spm=sentinel-github.wiki.0.0.0)

![](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/4318894761/p553342.png)

若您已是 Sentinel 用户并接入了 [开源 Sentinel 控制台](https://github.com/alibaba/Sentinel/wiki/%E6%8E%A7%E5%88%B6%E5%8F%B0)，您只需替换一下依赖，甚至仅需挂载 Java Agent 即可快速接入到 MSE Sentinel 控制台。