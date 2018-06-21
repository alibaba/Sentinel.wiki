## block logs

All blocks will be recorded in `<user directory>/logs/csp/sentinel-block.log`. It contains following info:

```
2014-06-20 16:35:10|1|sayHello(java.lang.String,long),FlowException,default,origin|61,0
2014-06-20 16:35:11|1|sayHello(java.lang.String,long),FlowException,default,origin|1,0
```
1. `2014-06-20 16:35:10`timestamp
2. `1`resource index
3. `sayHello(java.lang.String,long)`resource name
4. `XXXException`block reason, `FlowException` is blocked by flow rules, `DegradeException` is blocked by degrade rules，`SystemException`is blocked by system rules
5. `default`the `limitApp` defined in rule
6. `origin`the blocked reource's origin. it might be empty
7. `61,0`61 the block count, 0 can be ignored

## resource run time log

resources run-time info will be generated in `<user directory>/logs/csp/<port>-metrics.log.2018-06-21'. By default, the port no is 8719.

```
1529573107000|2018-06-21 17:25:07|sayHello(java.lang.String,long)|10|10|3601|0|2
```
1. `1529573107000`timestamp in milseconds
2. `2018-06-21 17:25:07`date
3. `sayHello(java.lang.String,long)`resource name
4. `10`the incoming count of the resource  per second
5. `10`the success count of the resource per second
6. `3601`the block count of the resource per second
7. `0`the exception count of the resource per second
8. `2`the avg resource response time per second

## other logs
all other info is recorded i  `<user directory>/logs/csp/record.log`
