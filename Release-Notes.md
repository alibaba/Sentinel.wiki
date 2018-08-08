# 0.1.1

- Add Nacos data source ([#8](https://github.com/alibaba/Sentinel/pull/8))
- Use named thread factory for clear identification ([#10](https://github.com/alibaba/Sentinel/pull/10))
- Add ZooKeeper data source ([#33](https://github.com/alibaba/Sentinel/pull/33), [@guonanjun](https://github.com/guonanjun))
- Add Sentinel annotation and AspectJ support ([#43](https://github.com/alibaba/Sentinel/pull/43))
- Add default fallback support for Dubbo adapter
- Enhance error handling when parsing bad dashboard addresses (fixes [#38](https://github.com/alibaba/Sentinel/issues/38))
- Fix bugs about runtime port and heartbeat sending logic (fixes [#20](https://github.com/alibaba/Sentinel/issues/20))
- Refine degrade rule checking and default value of flow rule attributes

Thanks for the contributors: [@guonanjun](https://github.com/guonanjun), [@manzhizhen](https://github.com/manzhizhen), [@xg1907](https://github.com/xg1907)