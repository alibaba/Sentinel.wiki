When an entry is created, a series of slots are created as well. These slots have different responsibilities, some for creating calling trace; some for collecting and calculating run-time information, some for actions such as flow control, etc. Users can also add additional logic by customizing slots, but following three slots are fundamental.

<img src="https://github.com/alibaba/Sentinel/blob/master/doc/image/slots.gif" width="600" height="250" />

##  Tree Node Builder -- NodeSelectorSlot: build a calling trace
```
 ContextUtil.enter("entrance1", "appA", null, EntryType.IN);
 Entry nodeA = SphU.entry("nodeA");
 if (nodeA != null) {
    nodeA.exit();
 }
 ContextUtil.exit();
``` 
Above code will generate following structure in memory:
```
 	     machine-root
                 /     
                /
           Entrance1
              /
            /   
      DefaultNode(nodeA)
```
Each DefaultNode is identified by both the resource id and entry name. In other words, one resource id, may generate multiple default nodes;

```
  ContextUtil.enter("entrance1", "appA", null, EntryType.IN);
  Entry nodeA = SphU.entry("nodeA");
  if (nodeA != null) {
    nodeA.exit();
  }
  ContextUtil.exit();
  ContextUtil.enter("entrance2", "appA", null, EntryType.IN);
  nodeA = SphU.entry("nodeA");
  if (nodeA != null) {
    nodeA.exit();
  }
  ContextUtil.exit();

``` 
Above code will generate the following structure in memory:
``` 
     	          machine-root
                    /       \   
                   /         \
             Entrance1     Entrance2
                /             \
               /               \
      DefaultNode(nodeA)   DefaultNode(nodeA)
``` 
We can also check this structure by calling 
curl http://localhost:8719/tree?type=root

##  Cluster Node builder
This slot maintains resources running statistics (response time, qps, thread, count, exception), and a list of callers as well which is marked by {@code Context.enter(origin)} One resource has only one cluster node, while one resource can have multiple default nodes.
The information can be query by 
{@code
  curl http://localhost:8719/origin?id=xxxx
} 

