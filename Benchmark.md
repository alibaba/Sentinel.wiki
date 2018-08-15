## 吞吐量对比

- CPU: Intel(R) Xeon(R) CPU E5-2650 v2 @ 2.60GHz (32 cores)
- OS: Linux 2.6.32-220.23.2.ali927.el5.x86_64

| Benchmark | Baseline (QPS) | With Sentinel (QPS) | 性能损耗 |
| -------- | -------- | -------- | -------- |
| length=25 | 604589.916 | 401687.765 | 33.56% |
| length=50 | 221307.617 | 192407.832 | 13.06% |
| length=100 | 97673.228 | 91535.146 | 6.28% |
| length=200 | 43742.960 | 42711.129 | 2.36% |
| length=500 | 15332.924 | 15171.024 | 1.06% |
| length=1000 | 7012.848 | 6984.036 | 0.41% |

![benchmark-single-thread-high-qps](https://user-images.githubusercontent.com/9434884/44128904-18baa1f6-a078-11e8-8dab-877afd9266eb.png)

![benchmark-single-thread-medium-qps](https://user-images.githubusercontent.com/9434884/44128919-2d79890e-a078-11e8-88ef-25c6e0b27164.png)