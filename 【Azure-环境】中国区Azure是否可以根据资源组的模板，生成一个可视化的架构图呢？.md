# 问题描述

这是一个国际版链接([https://docs.microsoft.com/en-us/answers/questions/370410/how-to-generate-architecture-diagram-from-azure-re.html](https://docs.microsoft.com/en-us/answers/questions/370410/how-to-generate-architecture-diagram-from-azure-re.html)), 介绍如何从 Azure 资源生成架构图。
![image](https://upload-images.jianshu.io/upload_images/26015776-e501ada7b85b44f5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

那么，在中国区的Azure中，是否也能生成资源模板呢？

# 问题解答

有的。

ARM Template Viewer是一种方式。这个工具是VS Code的一个插件，它根据您的ARM JSON模板文件生成带资源图表的架构图，协助了解资源组中各种Azure资源的关系架构图。
![image](https://upload-images.jianshu.io/upload_images/26015776-718bfb74fc647539.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
*使用步骤：从Azure Portal上下载的ARM Template.json文件使用Viscode打开，然后可以使用该模块的快捷键(Ctrl+ALT+Q)，来展示ARM Viewer *

更直接的第二种方式是：在Azure 资源组页面中，已经集成了可视化资源功能，可以直接在门户中查看：
![image](https://upload-images.jianshu.io/upload_images/26015776-b91031d16b3b4748.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 参考资料

如何从 Azure 资源生成架构图：[https://learn.microsoft.com/en-us/answers/questions/370410/how-to-generate-architecture-diagram-from-azure-re.html](https://learn.microsoft.com/en-us/answers/questions/370410/how-to-generate-architecture-diagram-from-azure-re.html)

ARM Template Viewer ： [https://marketplace.visualstudio.com/items?itemName=bencoleman.armview](https://marketplace.visualstudio.com/items?itemName=bencoleman.armview)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [ARM Template Viewer](https://www.cnblogs.com/lulight/tag/ARM%20Template%20Viewer/)
