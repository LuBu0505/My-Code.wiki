# 问题描述

使用Azure Cache for Redis服务，有时候需要监控Redis服务具体执行了那些命令？是否可以对它进行实时监视呢？
![image.png](https://upload-images.jianshu.io/upload_images/26015776-60a01cfc604fd95d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

可以的，Redis可以通过执行MONITOR命令，客户端可以将自己变为一个监视器，实时地接收并打印出服务器当前处理的命令情况的相关信息。 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-fc4583a86bbe26ae.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


`MONITOR` 的运行机制是 Redis 主线程将每一条接收到的命令实时推送给执行 `MONITOR` 的客户端，每当一个客户端向服务器发送一条命令请求时，服务器除了会处理这条命令请求之外，还会将关于这条命令请求的信息发送给所有监视器。

服务器发送给监视器的日志格式为：

> <timestamp> [<db> <client_ip:port>] "<command>" "<arg1>" "<arg2>" ...
> 
> 如：1772196631.153077 [0 172.16.0.4:34338] "client" "setname" "PORTAL_CONSOLE"
> 
> 说明：
> 
> 1：时间戳（timestamp）：为  UNIX Epoch 时间戳（以秒为单位，带微秒小数部分）表示自1970-01-01 00:00:00 UTC 起经过的秒数 + 微秒。如1772196631.153077 表示的时间为 2026-04-03 20:50:31.153（UTC+8）
> 2：数据库编号（db）：0 表示当前客户端正在访问 Redis 的第 0 号逻辑数据库（默认数据库）。
> 3：客户端来源（client_ip:client_port）：这表示请求来自 172.16.0.4 这台机器，通过端口 34338 与 Redis 建立连接。
> 4：Redis 指令（command -- "client" "setname" "PORTAL_CONSOLE" ）：表示将当前连接命名为 `PORTAL_CONSOLE`

在Azure Redis上的测试效果如下：
 ![redis monitor.gif](https://upload-images.jianshu.io/upload_images/26015776-5fc2ce7834b1b0b9.gif?imageMogr2/auto-orient/strip)


注意：因为Redis 本身是单线程模型，这意味着大量实时输出可能导致额外阻塞，所以不建议在生产环境上执行。

# 参考资料

MONITOR : [https://redis.io/docs/latest/commands/monitor/](https://redis.io/docs/latest/commands/monitor/)

> `MONITOR` is a debugging command that streams back every command processed by the Redis server. It can help in understanding what is happening to the database.
> 
> This command can both be used via `redis-cli` and via `telnet`.
> 
> The ability to see all the requests processed by the server is useful in order to spot bugs in an application both when using Redis as a database and as a distributed caching system.


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
