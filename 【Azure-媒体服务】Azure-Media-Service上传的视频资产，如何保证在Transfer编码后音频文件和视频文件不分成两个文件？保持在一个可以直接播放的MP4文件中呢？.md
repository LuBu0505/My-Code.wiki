# 问题描述

Azure Media Service上传的视频资产，如何保证在Transfer编码后音频文件和视频文件不分成两个文件？保持在一个可以直接播放的MP4文件中呢？

# 问题解答

Azure Media Service上提供的 Build-in Transform 生成的资产中，音频与视频分别存储在不同的文件中。通过自定义 StandardEncoderPreset 创建的 Transform 可以用来copy音视频到单个可以streaming播放的MP4文件。

### 第一步：把以下的内容保存在在  custom-preset.json 文件中
```
{
    "@odata.type": "#Microsoft.Media.StandardEncoderPreset",
    "codecs": [
        {
            "@odata.type": "#Microsoft.Media.CopyVideo"
        },
        {
            "@odata.type": "#Microsoft.Media.CopyAudio"
        }
    ],
    "formats": [
        {
            "@odata.type": "#Microsoft.Media.Mp4Format",
            "filenamePattern": "{Basename}_{Bitrate}{Extension}"
        }
    ]
}
```
### 第二步：使用az cli 指令创建 Transform
```
az ams transform create --account-name <your media service name>--resource-group <your group name> --name transformname-copy-to-single-file --preset custom-preset.json
```

### 第三步: 在Media Service的页面中，用创建的 <transformname-copy-to-single-file> 来编码上传的资产文件

Media Services -->  Transforms + jobs --> Create a job ...
![image.png](https://upload-images.jianshu.io/upload_images/26015776-6b1c7eb5285f3db3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

**az ams transform create** ：[https://learn.microsoft.com/en-us/cli/azure/ams/transform?view=azure-cli-latest#az-ams-transform-create-examples](https://learn.microsoft.com/en-us/cli/azure/ams/transform?view=azure-cli-latest#az-ams-transform-create-examples)

**CopyVideo and CopyAudio** : [https://learn.microsoft.com/en-us/rest/api/media/transforms/create-or-update?tabs=HTTP#copyaudio](https://learn.microsoft.com/en-us/rest/api/media/transforms/create-or-update?tabs=HTTP#copyaudio)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
