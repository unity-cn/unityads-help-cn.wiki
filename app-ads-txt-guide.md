# Unity中app-ads.txt设置指南
随着2017年9月Authorized Digital Sellers specification(Ads.txt)规范的发布，IAB Tech Lab现在已将该规范进一步扩展到APP生态系统，以打击欺诈并对您的创收产生积极影响。Unity是app-ads.txt的坚定支持者。虽然它不能解决移动应用广告交易中的所有违规行为，但它确实创建了一个更健康的生态系统，在整个供应链中具有更大的问责制和透明度。Unity现已支持对app-ads.txt的设置。


### 可以通过两个步骤设置app-ads.txt

#### 步骤1：
应用程序发布者应该确保在应用程序商店中填写的开发者网站（Developer website）字段是最新的。填写后该网站将被用来检索app-ads.txt文件。

* 开发者在应用商店上传应用的时候，应用商店会要求开发者填写开发者的网站信息，既Developer website。
<img src="https://github.com/unity-cn/unityads-help-cn/wiki/images/app-ads-txt-developer-website.png" height="300">  

* 如果您没有个人网站，可以借助免费服务生成网页，如：

https://www.wix.com/

http://appreviewdesk.com/index.php?page=sample_websites

#### 步骤2：
应用程序发布者应将名为“app-ads.txt”的文件上传到所填写的网站。将“/app-ads.txt”文件发布在网站的根域和有需要的子域上（仅在特定子域具有不同的广告系统的情况下）。

##### 示例：https://www.***.com/app-ads.txt

更多详细关于的详细信息，请参考：https://iabtechlab.com/ads-txt/

### 怎样设置Unity的app-ads.txt？

#### 首次设置 app-ads.txt

1. 前往[Dashboard](https://dashboard.unity3d.com/)。
2. 点击Dashboard左上角的菜单中，选择**Monetize -> Organization -> Settings**。
3. 在**Organization info**找到**Developer Website**。
4. 将之前在应用商店填写的开发者的网站写入并保存，格式如：`https://www.unity3d.com`。
5. 滚动到下一个面板**App-ads.txt**。
6. **App-Ads URL**应该已经被自动填充。格式如：`https://www.unity3d.com/app-ads.txt`。如果未填写，请参阅本[网站根目录](https://www.seobility.net/en/wiki/Root_Directory)文档。
7. 您将看到以文件要求的格式显示的授权数字卖家列表。
8. 打开文本编辑器，然后使用复制图标将列表复制到剪贴板。
9. 从此列表中创建一个 app-ads.txt 文件。
10. 将 app-ads.txt 文件复制到开发者网站的根目录，以便可以在 app-ads URL 字段中列出的位置找到它。

如果一切正常，您将看到一条消息，通知您此时不需要任何操作。

**重要提示：**此列表可能会随着时间的推移而更改。请每月或在收到通知时检查设置页面。

#### 维护 app-ads.txt

请务必定期访问 app-ads.txt 设置以查看是否有任何更改，或者响应您收到的错误消息或通知。

以下是可能发生的一些问题，以及如何解决这些问题。

**问题：网站缺失/不正确/未实施 app-ads.txt**

```
We could not find your app-ads.txt at the given App-Ads URL.` `Review your Developer Website field in the Organization Info section above.` `If you haven't already, please create your app-ads.txt file.
```

**解决方案：** 检查*Organization Info*部分中的**Developer Website**字段是否准确。确保也列出了正确的[网站根目录](https://www.seobility.net/en/wiki/Root_Directory)。

**问题：缺少一些 app-ads.txt 项**

```
You are missing some app-ads.txt entries. Please include the missing strings below in your app-ads.txt file.
```

**解决方案：**

1. 导航到**Monetize -> Organization-> Settings-> Organization Info -> App-ads.txt**。
2. 找到 app-ads.txt 文件并打开它。
3. 点击复制图标将 app-ads列表内容复制到你的 app-ads.txt 文件中。
4. 如果想创建完整的 app-ads.txt 文件，请点击**Show Full List**，然后将其复制到 app-ads.txt 中。

[阅读此处](https://unityads.unity3d.com/help/resources/app-ads-txt-support)以了解更多信息。



##### 注：

* Developer ID可以在Dashboard上的“Settings” 选项卡下找到

* 如有多个Developer ID，可另取一行填写

更多设置app-ads.txt的内容可以在[App-ads.txt Publisher Advisory](https://iabtechlab.com/wp-content/uploads/2018/11/IABTechLab_-App-ads.txt_publisher_advisory.pdf)中找到。

