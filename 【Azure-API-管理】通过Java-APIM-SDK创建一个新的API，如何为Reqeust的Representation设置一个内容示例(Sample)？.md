# 问题描述

在使用API Management服务时，以Echo API（默认创建）举例，它会在Request的body部分默认设置一个SAMPLE指，这样在测试接口时候，就会有默认的Body内容，我们只需要根据JSON值就可以了。测试非常便捷。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-117dcd07eb19f021.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


那么，如果需要通过Java APIM的SDK来创建一个新接口，并且为它设置SAMPLE值，如何来实现呢？

# 问题解答

查看源代码文件，可以使用 withExamples 方法来实现 `public RepresentationContract withExamples(Map<String,ParameterExampleContract> examples)`

**源文件路径**：[https://docs.microsoft.com/en-us/java/api/com.azure.resourcemanager.apimanagement.models.representationcontract.withexamples?view=azure-java-preview](https://docs.microsoft.com/en-us/java/api/com.azure.resourcemanager.apimanagement.models.representationcontract.withexamples?view=azure-java-preview)
![image.png](https://upload-images.jianshu.io/upload_images/26015776-cf996ac6a753c6d6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 示例代码包含三部分

**第一部分：**以Vehicle为原型，生成ParameterExampleContract对象
```
Vehicle vehicle = new Vehicle().withVehicleType("vehicleType").withSpeedUnit("KM").withMaxSpeed(125).withAvgSpeed(90);
ParameterExampleContract parameterExample = new ParameterExampleContract().withValue(vehicle);
```

**第二部分：**把第一部分生成的对象，加入到Map对象
```
Map<String, ParameterExampleContract> map = new HashMap<String, ParameterExampleContract>();
map.put("default", parameterExample);
```

***注意**：一定要设置Map的Key，第一个参数一定要为 default。*

**第三部分：**在APIM的manager创建函数中使用map对象
```
manager
        .apiOperations()
        .define("newoperations")
        .withExistingApi("rg1", "apimService2", "echo-api")
        .withDisplayName("test sample")
        .withMethod("POST")
        .withUrlTemplate("/user1")
        .withTemplateParameters(Arrays.asList())
        .withDescription("This can only be done by the logged in user.")
        .withRequest( new RequestContract()
                        .withDescription("Created user object")
                        .withQueryParameters(Arrays.asList())
                        .withHeaders(Arrays.asList())
                        .withRepresentations(
                                Arrays
                                        .asList( new RepresentationContract()
                                                        .withContentType("application/json")
                                                        .withExamples(map)
                                                        .withTypeName("User"))))
        .withResponses(
                Arrays.asList( new ResponseContract()
                                .withStatusCode(200)
                                .withDescription("successful operation")
                                .withRepresentations(
                                        Arrays.asList( new RepresentationContract()
                                                        .withContentType("application/xml"), new RepresentationContract()
                                                        .withContentType("application/json")))
                                .withHeaders(Arrays.asList())))
        .create();
```
**附录一：**第一部分中Vehicle 类的定义截图
![image.png](https://upload-images.jianshu.io/upload_images/26015776-f99b3d9cbd39fda0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**附录二：**创建成功后的截图
![image.png](https://upload-images.jianshu.io/upload_images/26015776-9377646cc88c38c5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 参考资料

Azure Resource Manager ApiManagement client library for Java: [https://docs.microsoft.com/en-us/java/api/overview/azure/resourcemanager-apimanagement-readme?view=azure-java-preview](https://docs.microsoft.com/en-us/java/api/overview/azure/resourcemanager-apimanagement-readme?view=azure-java-preview)

**RepresentationContract.withExamples(Map<String,ParameterExampleContract> examples) Method** ： [https://docs.microsoft.com/en-us/java/api/com.azure.resourcemanager.apimanagement.models.representationcontract.withexamples?view=azure-java-preview](https://docs.microsoft.com/en-us/java/api/com.azure.resourcemanager.apimanagement.models.representationcontract.withexamples?view=azure-java-preview)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure API 管理】](https://www.cnblogs.com/lulight/category/1829104.html)

标签: [APIM](https://www.cnblogs.com/lulight/tag/APIM/), [APIM JAVA Create API](https://www.cnblogs.com/lulight/tag/APIM%20JAVA%20Create%20API/), [Map<string, parameterexamplecontract="" style="margin: 0px; padding: 0px;"> map</string,>](https://www.cnblogs.com/lulight/tag/Map%3CString%2C%20ParameterExampleContract%3E%20map/), [RepresentationContract withExamples](https://www.cnblogs.com/lulight/tag/RepresentationContract%20withExamples/)
