# 问题描述

通过 az rest --method get  如何获得Event Hub Entity 级的统计指标？

# 问题解答

查阅文档  [https://learn.microsoft.com/en-us/rest/api/monitor/metrics/list?tabs=HTTP](https://learn.microsoft.com/en-us/rest/api/monitor/metrics/list?tabs=HTTP) ,  可以通过 **filter **参数指定 **EntityName eq '*' ** 或者** EntityName eq '<entity-name>'**。

Windows系统的CMD中，使用AZ CLI测试：
```
# EntityName eq '*' 
az rest --debug --method get --url "/subscriptions/<your subscription id>/resourceGroups/<your resource group>
/providers/Microsoft.EventHub/namespaces/<event-hub-name>/providers/microsoft.Insights/metrics?
timespan=2022-08-31T07:03:32.960Z/2022-08-31T07:57:34.794Z
&interval=PT5M&metricnames=IncomingRequests&aggregation=total
&metricNamespace=microsoft.eventhub%2Fnamespaces&top=10
&orderby=total desc&
$filter=EntityName eq '*'
&api-version=2019-07-01" 

# EntityName eq 'entity-name' 

az rest --method get --url "/subscriptions/<your subscription id>/resourceGroups/<your resource group>
/providers/Microsoft.EventHub/namespaces/<event-hub-name>/providers/microsoft.Insights/metrics?
timespan=2022-08-31T07:03:32.960Z/2022-08-31T07:57:34.794Z
&interval=PT5M&metricnames=IncomingRequests&aggregation=total
&metricNamespace=microsoft.eventhub%2Fnamespaces&top=10
&orderby=total desc
&$filter=EntityName eq 'kafka-test'
&api-version=2019-07-01"

```

Linux系统中，需要对url参数中的$filter进行转义，变为 $filter 。 
```

az rest --debug --method get --url "/subscriptions/<your subscription id>/resourceGroups/<your resource group>
/providers/Microsoft.EventHub/namespaces/<event-hub-name>/providers/microsoft.Insights/metrics?
timespan=2022-08-31T07:03:32.960Z/2022-08-31T07:57:34.794Z
&interval=PT1M
&metricnames=SuccessfulRequests
&aggregation=total
&metricNamespace=microsoft.eventhub%2Fnamespaces
&top=10
&orderby=total asc
&\$filter=EntityName eq 'kafka-test'
&api-version=2019-07-01" 

```

# 参考资料

Metrics - List：[https://learn.microsoft.com/en-us/rest/api/monitor/metrics/list?tabs=HTTP](https://learn.microsoft.com/en-us/rest/api/monitor/metrics/list?tabs=HTTP)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 事件中心】](https://www.cnblogs.com/lulight/category/1829110.html)

标签: [$filter=EntityName eq '*'](https://www.cnblogs.com/lulight/tag/%24filter%3DEntityName%20eq%20%27%2A%27/), [获得Event Hub Entity 级的统计指标](https://www.cnblogs.com/lulight/tag/%E8%8E%B7%E5%BE%97Event%20Hub%20Entity%20%E7%BA%A7%E7%9A%84%E7%BB%9F%E8%AE%A1%E6%8C%87%E6%A0%87/)
