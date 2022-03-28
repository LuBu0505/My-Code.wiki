# 问题描述

为App Service For Linux配置CI/CD，源代码在GitHub私有库中，在发布时候报错 Cannot find SourceControlToken with name Bitbucket. 这样的情况如何来解决呢？在参考了文章

*   1：[AZURE CONTINUOUS DEPLOYMENT USING GIT PRIVATE REPOS](https://erikschlegel.com/2015/06/20/azure-continuous-deployment-using-git-private-repos/)

*   2：[Continuous deployment](https://github.com/projectkudu/kudu/wiki/Continuous-deployment#setting-up-continuous-deployment-using-manual-steps)

得知需要在GitHub/Bitbucket/GitLab中配置Deploy Key。 那么我们如何来获取这个Key呢？

# 问题解答

### 第一步: 在App Service门户的Deployment Center页面获取用户名和密码
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-3f927a078475589c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 第二步: 组合获取 SSH Key 的请求URL 
```
 https://<$用户名>:<密码>@<站点名>.scm.chinacloudsites.cn/api/sshkey?ensurePublicKey=1 
```
*   <用户名>：使用第一步中的UserName代替，注意，只需要 后面的部分，需要包含符号
*   <密码> ：第一步截图中的Password内容
*   <站点名> ：当前Web App的名称

### 第三步: 通过Postman或者curl 获取到 ssh-rsa Key
```
curl https://$xxxxx:qr3kuR7ygxxxxxxxxxcDt@xxxxxxx.scm.chinacloudsites.cn/api/sshkey?ensurePublicKey=1
```
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b87bba32794b97e6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 附录一： 如何在App Service for Linux中查看 .ssh 文件夹

登录到SSH页面：https://yourappservicename.scm.chinacloudsites.cn/webssh/host 
```
# find / -name .ssh

# cd /home/xxxxxxxxxxxxxxxxxxx??????????????????/.ssh

# ls -l
```

查找截图:
![image.png](https://upload-images.jianshu.io/upload_images/26015776-f6505bbf99991c79.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 参考文档
1：[https://erikschlegel.com/2015/06/20/azure-continuous-deployment-using-git-private-repos/ ](https://erikschlegel.com/2015/06/20/azure-continuous-deployment-using-git-private-repos/%20)

2：[https://github.com/projectkudu/kudu/wiki/Continuous-deployment#setting-up-continuous-deployment-using-manual-steps](https://github.com/projectkudu/kudu/wiki/Continuous-deployment#setting-up-continuous-deployment-using-manual-steps)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [App Service for Linux](https://www.cnblogs.com/lulight/tag/App%20Service%20for%20Linux/), [获取GitHub私有库(Private Repos)的Deploy Key](https://www.cnblogs.com/lulight/tag/%E8%8E%B7%E5%8F%96GitHub%E7%A7%81%E6%9C%89%E5%BA%93%28Private%20Repos%29%E7%9A%84Deploy%20Key/)
