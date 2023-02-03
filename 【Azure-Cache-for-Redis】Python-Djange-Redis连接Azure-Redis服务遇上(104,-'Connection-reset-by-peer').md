# 问题描述

使用Python连接Azure Redis服务，因为在代码中使用的是Djange-redis组件，所以通过如下的配置连接到Azure Redis服务：
```
 CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": "redis://xxxxxxxxx.redis.cache.chinacloudapi.cn:6380/1",
        "OPTIONS": {
            "CLIENT_CLASS": "django_redis.client.DefaultClient",
        }
    }
}
```

[![复制代码](https://upload-images.jianshu.io/upload_images/26015776-46128328f1b0a01b.gif?imageMogr2/auto-orient/strip)](javascript:void(0); "复制代码") 

但是当部署到AKS中后，发现一直报错 [ERROR][testdjangeredis.py:109]Error while reading from xxxxxxxxx.redis.cache.chinacloudapi.cn:6380 : (104, 'Connection reset by peer')
![image](https://upload-images.jianshu.io/upload_images/26015776-4d0c810ca0b8f3ab.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解答

查看Django-redis的官方文档，对 cache backend 中Location的介绍为：

URL 格式举例
1.  redis://[:password]@localhost:6379/0
2.  rediss://[:password]@localhost:6380/0
3.  unix://[:password]@/path/to/socket.sock?db=0

支持三种 URL scheme :
*   redis://: 普通的 TCP 套接字连接
*   rediss://: SSL 包裹的 TCP 套接字连接
*   unix://: Unix 域套接字连接

指定数据库数字的方法:
*   db 查询参数, 例如: redis://localhost?db=0
*   如果使用 redis:// scheme, 可以直接将数字写在路径中, 例如: redis://localhost/0

在仔细对比配置，发现连接Azure Redis的时候使用SSL 6380端口，而Djange-Redis的配置中 scheme 还继续使用的 redis://，而不是rediss://，所以导致 Connection reset。

为了解决以上问题，直接修改Location设置为：redis**s**://xxxxxxxxx.redis.cache.chinacloudapi.cn:**6380**/1 即可！
```
 CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": "rediss://xxxxxxxxx.redis.cache.chinacloudapi.cn:6380/1",
        "OPTIONS": {
            "CLIENT_CLASS": "django_redis.client.DefaultClient",
        }
    }
}
```


## 附录一：在机器人ChatGPT中寻求 djange_redis 配置答案

### 问题一：如何配置djange_redis:
![image](https://upload-images.jianshu.io/upload_images/26015776-aa16678561352c82.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 问题二：如何设置Djange_redis的超时时间
![image](https://upload-images.jianshu.io/upload_images/26015776-84d9a29bc7dce3dd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 问题三：如何设置djange_redis的keep_alive
![image](https://upload-images.jianshu.io/upload_images/26015776-70b33269922f1027.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 问题四：如何启用djange_redis SSL
 ![image](https://upload-images.jianshu.io/upload_images/26015776-c43403b8c05ea317.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 问题五：启用django-redis的SSL并通过6380端口连接示例
![image](https://upload-images.jianshu.io/upload_images/26015776-381146d81ad550fa.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

django-redis 中文文档：[https://django-redis-chs.readthedocs.io/zh_CN/latest/index.html](https://django-redis-chs.readthedocs.io/zh_CN/latest/index.html)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Redis 缓存】](https://www.cnblogs.com/lulight/category/1829107.html)

标签: [Python djange-redis](https://www.cnblogs.com/lulight/tag/Python%20djange-redis/), [rediss://xxxxx.redis.cache.chinacloudapi.cn:6380/1](https://www.cnblogs.com/lulight/tag/rediss%3A%2F%2Fxxxxx.redis.cache.chinacloudapi.cn%3A6380%2F1/), [redis://xxxxx.redis.cache.chinacloudapi.cn:6379/1](https://www.cnblogs.com/lulight/tag/redis%3A%2F%2Fxxxxx.redis.cache.chinacloudapi.cn%3A6379%2F1/), [104, 'Connection reset by peer'](https://www.cnblogs.com/lulight/tag/104%2C%20%27Connection%20reset%20by%20peer%27/), [ChatGPT for djange-redis](https://www.cnblogs.com/lulight/tag/ChatGPT%20for%20djange-redis/)
