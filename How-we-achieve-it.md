When an entry is created, a series of slots are created as well. These slots have different responsibilities, some for creating calling trace; some for calculating their run-time information, some for actions such as flow control, etc. Users can also adding its own logic by customizing slots, but following three slots are the foundation slots.

![slot chains](https://github.com/alibaba/Sentinel/blob/master/doc/image/slots.gif)

##  Tree Node Builder -- NodeSelectorSlot: build a calling trace
```
 ContextUtil.enter("entrance1", "appA", null, EntryType.IN);
 Entry nodeA = SphU.entry("nodeA");
 if (nodeA != null) {
    nodeA.exit();
 }
 ContextUtil.exit();
}
``` 
Above code will generate the following structure in memory:
```
 	     machine-root
                 /     
                /
           Entrance1
              /
            /   
      DefaultNode(nodeA)
```
The clusterNode is uniquely identified in memory by the ResourceId; the DefaultNode is identified by both the resource id and entry. In other words, one resource id, will generate multiple default node but only one cluster node;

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
}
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
 

