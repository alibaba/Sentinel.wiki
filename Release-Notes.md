# 0.2.0

This is a milestone version including new cool features like asynchronous invocation support and flow control by frequent (hot spot) parameters.

TODO

# 0.1.2

This is a bug-fix version, including bug fixes and enhancement:

TODO

# 0.1.1

- Add Nacos data source extension ([#8](https://github.com/alibaba/Sentinel/pull/8))
- Use named thread factory for clear identification ([#10](https://github.com/alibaba/Sentinel/pull/10))
- Add ZooKeeper data source extension ([#33](https://github.com/alibaba/Sentinel/pull/33), [@guonanjun](https://github.com/guonanjun))
- Add Sentinel annotation and AspectJ support ([#43](https://github.com/alibaba/Sentinel/pull/43))
- Add default fallback support for Dubbo adapter
- Add Apollo data source extension ([#46](https://github.com/alibaba/Sentinel/pull/46), [@nobodyiam](https://github.com/nobodyiam))
- Optimize for statistic data structures (leap array)
- Enhance error handling when parsing bad dashboard addresses (fixes [#38](https://github.com/alibaba/Sentinel/issues/38))
- Fix bugs about runtime port and heartbeat sending logic (fixes [#20](https://github.com/alibaba/Sentinel/issues/20))
- Refine degrade rule checking and default value of flow rule attributes
- Remove `sentinel-spring-boot-starter` module (replaced by `spring-cloud-starter-sentinel` module in Spring Cloud Alibaba)

Thanks for the contributors: [@guonanjun](https://github.com/guonanjun), [@manzhizhen](https://github.com/manzhizhen), [@nobodyiam](https://github.com/nobodyiam), [@xg1907](https://github.com/xg1907)