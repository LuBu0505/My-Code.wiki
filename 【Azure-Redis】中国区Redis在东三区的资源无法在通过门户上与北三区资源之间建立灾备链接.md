# 问题描述

为应用启用灾备管理，在北三区建立了一个Azure Redis，同时，在东三区也建立了一个同样的Prem级Redis服务。但是在建立灾备(DR:Disease Recovery)时候，却无法选择东三区的资源。
  


# 问题解答

目前(2023-12-05)，中国Azure的东三区是作为北三区的Available Zone存在的，普通的用户是无法直接在东三区创建资源的。如果您已经启用了东三区资源(特殊用户)，那么只能通过Azure CLI来实现两个Redis之间的Geo-Replication 创建。

**az redis server-link create ： **[https://learn.microsoft.com/en-us/cli/azure/redis/server-link?view=azure-cli-latest#az-redis-server-link-create](https://learn.microsoft.com/en-us/cli/azure/redis/server-link?view=azure-cli-latest#az-redis-server-link-create)

```
az redis server-link create --name --replication-role {Primary, Secondary} --resource-group --server-to-link 

``` 


# 参考资料

Geo-replication prerequisites : [https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-geo-replication#geo-replication-prerequisites](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-geo-replication#geo-replication-prerequisites)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
