
* [简介](https://github.com/alibaba/Sentinel/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8#%E7%AE%80%E4%BB%8B)
* [定义资源](https://github.com/alibaba/Sentinel/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8#%E5%AE%9A%E4%B9%89%E8%B5%84%E6%BA%90)
  * [抛出异常的方式定义资源](https://github.com/alibaba/Sentinel/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8#%E6%8A%9B%E5%87%BA%E5%BC%82%E5%B8%B8%E7%9A%84%E6%96%B9%E5%BC%8F%E5%AE%9A%E4%B9%89%E8%B5%84%E6%BA%90)
  * [返回布尔值方式定义资源](https://github.com/alibaba/Sentinel/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8#%E8%BF%94%E5%9B%9E%E5%B8%83%E5%B0%94%E5%80%BC%E6%96%B9%E5%BC%8F%E5%AE%9A%E4%B9%89%E8%B5%84%E6%BA%90)
  * [判断异常](https://github.com/alibaba/Sentinel/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8#%E5%88%A4%E6%96%AD%E5%BC%82%E5%B8%B8%E5%BC%82%E5%B8%B8%E6%98%AF%E5%90%A6%E4%B8%BA%E9%99%90%E6%B5%81%E9%99%8D%E7%BA%A7%E5%BC%82%E5%B8%B8)

* [定义规则](https://github.com/alibaba/Sentinel/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8#%E5%AE%9A%E4%B9%89%E8%A7%84%E5%88%99)
  *  [规则的定义](https://github.com/alibaba/Sentinel/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8#%E8%A7%84%E5%88%99%E7%9A%84%E5%AE%9A%E4%B9%89)
  * [查询修改规则](https://github.com/alibaba/Sentinel/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8#%E6%9F%A5%E8%AF%A2%E6%9B%B4%E6%94%B9%E8%A7%84%E5%88%99)
  * [定制规则推送方式](https://github.com/alibaba/Sentinel/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8#%E5%AE%9A%E5%88%B6%E8%87%AA%E5%B7%B1%E7%9A%84%E6%8C%81%E4%B9%85%E5%8C%96%E8%A7%84%E5%88%99)


# Introduction

There are mainly 2 steps to use Sentinel:
1. Define resource
2. Define rules

These two steps don’t have to be synchronized. As long as the resources are defined, you can add rules as necessary. Resources can be applied to multiple rules simultaneously.

Sentinel provides adaptions to popular frameworks as well. After introducing these adapters, services and methods provided by these framework are defined as resources by default. 

# Define Resource

###  "try" and "catch" mode
```java
  Entry entry = null;
  try{   
      entry = SphU.entry("hellowrold");
    /**
    * code logic
    */
  } catch (BlockException e1) {
    //resource is rejected
    /**
    * logic to handle exception
    */
  }finally{
    if(entry != null){
      entry.exit();
    }
  }
}
```
### Bool Mode
```java
  if(SphO.entry("helloworld")){
    try {
      /**
      * code logic
      */
    } finally {
      SphO.exit();
    }
  }else{
    //resource is rejected
    /**
    * logic to handle exception
    */
  }
}
```

### Adapters to Popular Frameworks

Details please check: [Adapters to popular frameworks](https://github.com/alibaba/Sentinel/wiki/%E4%B8%BB%E6%B5%81%E6%A1%86%E6%9E%B6%E7%9A%84%E9%80%82%E9%85%8D)

# Define Rules
Sentinel provides APIs for users to modify their rules which can be integrated with various kinds of rule repository, such as configuration server, sql, etc.

## Definitions of Rule

There are 3 kinds：**Flow control rule**、**Circuit breaking rule**　and **System protection rule**。

### Flow control rule (FlowRule)

#### Definition:
key fields：

| field| description|default value
| :----: | :----| :----|
| resource| resource name, defined in entry() ||
| count| threshold ||
| grade| calculated by QPS or concurrent thread count |QPS|
| limitApp| refer to specified caller|default|
| strategy| by resource itself or other resource (refResource)，or entry (refResource)|resource itself|
| controlBehavior| reject directly，queue，slow start up|reject directly|

one resource can apply more than 1 rules

#### API
API:FlowRuleManager.loadRules() can be used to configure rules.

```java
private static void initFlowQpsRule() {
        List<FlowRule> rules = new ArrayList<FlowRule>();
        FlowRule rule1 = new FlowRule();
        rule1.setResource(KEY);
        // set limit qps to 20
        rule1.setCount(20);
        rule1.setGrade(RuleConstant.FLOW_GRADE_QPS);
        rule1.setLimitApp("default");
        rules.add(rule1);
        FlowRuleManager.loadRules(rules);
    }
```

More details please refer to: [Flow control](https://github.com/alibaba/Sentinel/wiki/%E6%B5%81%E9%87%8F%E6%8E%A7%E5%88%B6)

### Circuit Break (DegradeRule)

Key fields:

| field| description|default value
| :----: | :----| :----|
| resource| resource name ||
| count| threshold ||
| grade| by response time or exception ratio |response time|
| timeWindow| degrade time window||

one resource can apply more than 1 rules

### API
API:DegradeRuleManager.loadRules() can be used to configure rules.
```java
 private static void initDegradeRule() {
        List<DegradeRule> rules = new ArrayList<DegradeRule>();
        DegradeRule rule = new DegradeRule();
        rule.setResource(KEY);
        // set threshold rt, 10 ms
        rule.setCount(10);
        rule.setGrade(RuleConstant.DEGRADE_GRADE_RT);
        rule.setTimeWindow(10);
        rules.add(rule);
        DegradeRuleManager.loadRules(rules);
    }
```
More details can refer to :[Circuit Break](https://github.com/alibaba/Sentinel/wiki/%E7%86%94%E6%96%AD%E9%99%8D%E7%BA%A7)

### System protection rule (SystemRule)

Key factors

| field| description |default value
| :----: | :----| :----|
| highestSystemLoad | threshold of Load1 |-1(not valid)|
| avgRt | average response time  |-1(not valid)|
| maxThread |concurrent thread count |-1(not valid)|

### API
API:SystemRuleManager.loadRules()
```java
 private static void initDegradeRule() {
        List<SystemRule> rules = new ArrayList<SystemRule>();
        SystemRule rule = new SystemRule();
        rule.setHighestSystemLoad(10);
        rules.add(rule);
        DegradeRuleManager.loadRules(rules);
    }
```
More details you can refer to:[System Protection](https://github.com/alibaba/Sentinel/wiki/%E7%B3%BB%E7%BB%9F%E8%B4%9F%E8%BD%BD%E4%BF%9D%E6%8A%A4)



### Manage Rules
Sentinel has provided HTTP commands to expose these rules. 

To use these commands, make sure that following library has been introduced:

```xml
<dependency>
    <groupId>com.alibaba.csp</groupId>
    <artifactId>sentinel-transport-simple-http</artifactId>
    <version>x.y.z</version>
</dependency>
```

#### Query command:

```shell
curl http://localhost:8719/getRules?type=<XXXX>
```

`type=flow` for flow rules;`type=degrade` for circuit breaking rules;`type=system` for system protection rules. Rules will be returned in JSON format。

#### Modification command:

```shell
curl http://localhost:8719/setRules?type=<XXXX>&data=<DATA>
```

其中，type 可以输入 `flow`、`degrade` 等方式来制定更改的规则种类，`data` 则是对应的 JSON 格式的规则。

## 定制自己的持久化规则

上面的规则配置，都是出于内存状态的。即如果应用发生了重启，这个规则就会失效。我们提供了开放的接口。你可以通过实现 [DataSource](https://github.com/alibaba/Sentinel/blob/master/sentinel-extension/src/main/java/com/alibaba/csp/sentinel/datasource/AbstractDataSource.java) 的方式，来自定义自己的持久化规则。通常我们的建议有：

1. 整合 Diamond，动态的实时刷新配置规则
2. 结合 SQL、GitHub 等来实现该规则
3. 配合 Dashboard 使用

更多的详情请参见: [动态规则配置](https://github.com/alibaba/Sentinel/wiki/%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%99%E6%89%A9%E5%B1%95)
