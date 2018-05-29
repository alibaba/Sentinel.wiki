每一个Entry的创建，伴随着也窗机

![slot chains](https://github.com/alibaba/Sentinel/blob/master/doc/image/slots.gif)
Sentinel对所有结点的统计都是在StatisticSlot完成的。我们知道，我们需要统计一个资源，在最近一段时间窗口内的RT，请求到来个数，成功的个数，活跃的thread count等。它的计算要求是:
* 保存当前一段时间的计数
* 实效时间的计数可以滑动滚出



统计的内容有:
```
class Window{
    private final LongAdder pass = new LongAdder(); //incoming request count
    private final LongAdder block = new LongAdder();//blocked request count
    private final LongAdder exception = new LongAdder();//exception count
    private final LongAdder rt = new LongAdder();//total response time
    private final LongAdder success = new LongAdder();//success request count
}
```
同时，我们每个格子都保存如下的信息:
```
public class WindowWrap<T> {
    //the length of the window
    private final long windowLength;  
    //start time of the window in milliseconds
    private long windowStart;
    //statistic value
    private T value;
}
```
通过使用WindowWrap<Window>可以代表每个格子的统计信息。通常windowLength代表这个格子的跨度；window start代表这个格子的起始时间。WindowWrap<Window>作为我们的基础数据，我们用此来实现滚动窗口。



1. 滚动窗口的数据结构

2. 当一个请求到来的时候，先检查当前的无锁环形链表是否窗口都合法
3. 统计

