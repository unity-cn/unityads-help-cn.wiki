Unity Ads SDK 2.0 - Android Integration Guide
=============================================

[这里][3]有一个Android集成示例.

如果是从 SDK 1.5.x 升级的话, 可以参考 [Android 升级指南](sdk_android_transition_guide).

下面是使用 Android Studio 集成 Unity Ads SDK 的步骤.

1. 从 GitHub 下载 [最新发布的集成包 **unity-ads.aar** ][2].
*  在 Android Studio 中创建或打开已有的 Android 项目.
*  通过导入 **unity-ads.aar** 来创建一个新的模块(module).
*  打开模块设置 (Module Settings) 并把刚刚新建的 unity-ads 模块添加为依赖(dependency).
*  在 Activity 中导入如下类和接口:
  * `import com.unity3d.ads.IUnityAdsListener;`
  * `import com.unity3d.ads.UnityAds;`
*  让这个 Activity 实现(implements) `IUnityAdsListener`  Android Studio 声明必须的回调方法 (callback methods).
*  在实现了`IUnityAdsListener`的 Activity 里, 调用`UnityAds.initialize(this, gameId, this)`来初始化 Unity Ads. 其中`gameId`可以在[Unity Ads dashboard][1]上找到.  
   _**Note:** Unity Ads 只初始化一次. SDK 2.0 的网络重连功能更加可靠. 您可以在没有网络连接的情况下尝试初始化, 之后 SDK 会在网络可用的时候再请求广告._
*  下面的代码示例展示了默认(_default_)的广告位:  
   `if (UnityAds.isReady()) { UnityAds.show(this); }`

Unity Ads SDK 2.0 在任何一次调用展示(show)方法时候, 都需要传入一个 Activity 作为参数 (如上面示例中的`this`).

更多信息请参考 [Unity Ads Android API 文档](sdk_android_api_reference). 也可以参考 [示例应用][4] 来了解如何在您的项目中集成 Unity Ads.

## Advanced Use Cases

一些高级的使用场景可以使用 Unity Ads 2.0 MetaData 库实现. 请参考以下指南以获得更多信息:

* [Guide for Server-to-Server (S2S) Redeem callbacks](sdk_metadata_s2s_callbacks)
* [Guide for mediation adapters](sdk_metadata_mediation)

[1]:https://dashboard.unityads.unity3d.com
[2]:https://github.com/Unity-Technologies/unity-ads-android/releases/latest
[3]:https://github.com/Unity-Technologies/unity-ads-android/tree/master/app
[4]:https://github.com/Unity-Technologies/unity-ads-android/blob/master/app/src/main/java/com/unity3d/ads/example/UnityAdsExample.java
