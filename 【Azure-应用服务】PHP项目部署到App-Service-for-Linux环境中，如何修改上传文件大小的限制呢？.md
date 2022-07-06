# 问题描述

PHP项目部署到App Service for Linux环境中，如何修改上传文件大小的限制呢？

# 问题解答

经过查询Azure App Service官方文档，可能通过在项目根目录下添加.htaccess文件，并使用 php_value upload_max_filesize 指令进行文件上传大小上限的修改。 如hp_value upload_max_filesize 10M。

.htaccess 文件的内容为：
```
php_value upload_max_filesize 1000M
php_value post_max_size 2000M
php_value memory_limit 3000M
php_value max_execution_time 180 
php_value max_input_time 180 
php_value display_errors On
php_value upload_max_filesize 10M
```

### 参考资料

**自定义非 PHP_INI_SYSTEM 指令**：[https://docs.azure.cn/zh-cn/app-service/configure-language-php?pivots=platform-linux#Customize-non-PHP_INI_SYSTEM%20directives](https://docs.azure.cn/zh-cn/app-service/configure-language-php?pivots=platform-linux#Customize-non-PHP_INI_SYSTEM%20directives)

[*END*]

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [App Service for Linux](https://www.cnblogs.com/lulight/tag/App%20Service%20for%20Linux/), [PHP Laravel](https://www.cnblogs.com/lulight/tag/PHP%20Laravel/), [php_value upload_max_filesize 10M](https://www.cnblogs.com/lulight/tag/php_value%20upload_max_filesize%2010M/)
