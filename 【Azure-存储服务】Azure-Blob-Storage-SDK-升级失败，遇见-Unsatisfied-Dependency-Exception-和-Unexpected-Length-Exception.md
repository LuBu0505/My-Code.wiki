# 问题描述

在升级Java Azure Blob Storage SDK的过程中，先后遇见了 **UnsatisfiedDependencyException** 和 **UnexpectedLengthException**.

### 错误一：Org.springframework.beans.factory UnsatisfiedDependencyException: Error creating bean with name 'azureFileServiceImpl': Unsatisfied dependency expressed through field 'blobServiceClient'.
![image](https://upload-images.jianshu.io/upload_images/26015776-580a4968ef54853a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 错误二：com.azure.core.exception UnexpectedLengthException Request body emitted 27183 bytes, less than the expected 31671447552 bytes.
![image](https://upload-images.jianshu.io/upload_images/26015776-adaca821302cf734.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解答

对于问题一：**UnsatisfiedDependencyException**  错误，一般来说，都是应用中引入包的版本不兼容导致，最好的办法就是升级到当前最新的版本。如把** springboot **版本升级到了**2.5.6，azure storage blob**版本升级到**12.13.0。**
![image](https://upload-images.jianshu.io/upload_images/26015776-b872a035798eb70c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

但当问题一解决后，引发了问题二：**com.azure.core.exception UnexpectedLengthException Request body emitted 27183 bytes, less than the expected 31671447552 bytes。**

经过对代码中涉及到 File Length， Size等代码的调试后，发现问题所在：Azure storage Blob 由12.4.0升级到12.13.0后，获取文件的 length 发生了变化。

**由旧版本的 file对象的 getTotalSpace()  变为 FileInputstream对象的 available() 。 **

**代码改动截图如下：**
![image](https://upload-images.jianshu.io/upload_images/26015776-829f04e8f05a004c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### 附录一：UploadExportFile 完整代码
```

@Service public class AzureServiceImpl implements AzureService{ 

    @Autowired private BlobServiceClient blobServiceClient;

    @Autowired private SysResourceMapper sysResourceMapper;

    @Autowired private SysOfflineExportMapper sysOfflineExportMapper;

    @Autowired private SysOfflineExportService sysOfflineExportService;

    @Override public boolean uploadExportFile(File file, SysOfflineExport export) {
        BlobContainerClient blobContainerClient = blobServiceClient.getBlobContainerClient("uploadblobdata"); if(!blobContainerClient.exists()){
            createBlobContainer();
        }
        FileInputStream fileInputStream; try {
            fileInputStream = new FileInputStream(file);
        } catch (FileNotFoundException e) {
            e.printStackTrace();
            export.setLog(e.getMessage());
            export.setStatus(OperationStatus.Done);
            export.setResultType(ResultType.Failed);
            sysOfflineExportService.updateByUuid(export); return false;
        } //long size = file.getTotalSpace();
        long size = fileInputStream.available();
        String fileName = export.getFilenames();
        BlobClient blobClient = blobContainerClient.getBlobClient(fileName);
        blobClient.upload(fileInputStream,size);
        String blobUrl = blobClient.getBlobUrl();
        export.setDownloadurl(blobUrl);
        sysOfflineExportService.updateByUuid(export); if(StringUtils.isNotBlank(blobUrl)){
            export.setStatus(OperationStatus.Done);
            export.setResultType(ResultType.Success);
            sysOfflineExportService.updateByUuid(export); return true;
        }
        export.setStatus(OperationStatus.Done);
        export.setLog("upload file to blob failed！");
        sysOfflineExportService.updateByUuid(export); return false;
    }

}
```

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 存储服务】](https://www.cnblogs.com/lulight/category/1906904.html)

标签: [Azure Storage Blob SDK Java](https://www.cnblogs.com/lulight/tag/Azure%20Storage%20Blob%20SDK%20Java/), [Unexpected Length Exception](https://www.cnblogs.com/lulight/tag/Unexpected%20Length%20Exception/), [Unsatisfied Dependency Exception](https://www.cnblogs.com/lulight/tag/Unsatisfied%20Dependency%20Exception/), [UnsatisfiedDependencyException](https://www.cnblogs.com/lulight/tag/UnsatisfiedDependencyException/), [UnexpectedLengthException](https://www.cnblogs.com/lulight/tag/UnexpectedLengthException/)
