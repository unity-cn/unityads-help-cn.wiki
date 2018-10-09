Unity Ads SDK 2.x - 集成指南
=====================================

感谢使用 Unity Ads. 这里是 Unity Ads 集成文档首页.  
Unity Ads是一家帮助游戏开发者在iOS和Android平台实现快速有效变现的视频广告平台. 广告集成步骤非常简单！  
  
您可以在Unity引擎环境下进行广告集成，也可以在iOS、Android项目环境下集成.  
但无论您采用何种集成方式，您都需要先在Unity广告后台注册广告位以获取集成广告所必须的Game ID和Placement ID.


## 注册Unity Ads Game ID

1. 使用浏览器访问Unity广告后台[Unity Ads dashboard][1]，使用您的Unity Developer Network [UDN][2] 账号进行登录, 如果您还没有UDN账户，请根据页面提示进行注册.
* 选择一个组织(organization).
* 选择 **NEW PROJECT** 并输入项目名字、Store ID、COPPA等信息.
* 系统默认会为每个平台各生成一个Game ID, 后面初始化Unity Ads SDK会用到Game ID. 
* 选择新建好的项目 > 选择变现(Monetization) > 选择平台(Platforms),即可见生成的Game ID:  
  ![image][3]
* 选择新建好的项目 > 选择变现(Monetization) > 选择广告位(Placements),即可见生成和自建的Placement ID
* 可选: 之后也可以选择任何平台进行进一步设置，和修改或者创建广告位等.  

更多操作截图可参考[《基本操作与集成手册》](https://github.com/unity-cn/unityads-help-cn/blob/master/Unity%20Ads%20Integration%20Manual.pdf) 

### Unity integration

* [Services Window 集成指南](chinese-unity-integration-guide-new)
* [Asset Package 集成指南](chinese-unity-integration-guide-new)

### Android integration

* [Android 升级指南(如果之前在使用1.5的话)](chinese_sdk_android_transition_guide)
* [Android 集成指南](chinese_sdk_android_integration_guide)
* [Unity Ads Android API 参考](chinese_sdk_android_api_reference)

### iOS integration

* [iOS 升级指南(如果之前在使用1.5的话)](chinese_sdk_ios_transition_guide)
* [iOS 集成指南](chinese_sdk_ios_integration_guide)
* [Unity Ads iOS API 参考](chinese_sdk_ios_api_reference)


[1]:https://operate.dashboard.unity3d.com/
[2]:https://id.unity.com/account/new
[3]:https://github.com/unity-cn/unityads-help-cn/wiki/images/ads_dashboard_project.png