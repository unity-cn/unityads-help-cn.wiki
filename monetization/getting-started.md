/*
Title: Getting Started  
Description: Step-by-step Guide to Getting Started with Unity Ads  
Sort: 1
*/

Unity Ads 是一个简单易用的移动游戏广告网络.

想要使用Unity Ads非常简单! 首先注册一个Unity Developer Network(UDN)账号, 然后可以参考各个平台的集成指导开始集成啦.

也可以在集成开发前先看看[视频广告设计指南][1]来学习如何设计视频广告.

## 注册

如果您还没有Unity Developer Network(UDN)账号, 在开始集成前需要先[注册一个][101], 如果您已经有UDN账号了, 可以跳过这一段.

> _**注意:** 我们正在进行账号迁移.  **2016年1月26号**之后需要使用UDN账号才能继续使用[旧的 Unity Ads admin][102]._
>
> _**对于更多细节以及如何使用UDN登录的介绍, 可以查看[账号迁移通知(Account Migration Notice)][2].**_

## Unity Ads Publisher Dashboard (开发者控制台)
* 请牢记[开发者控制台的地址](http://dashboard.unityads.unity3d.com/) <http://dashboard.unityads.unity3d.com/>
* 在 Unity Ads开发中, 最重要的 Game ID 和 Placement ID 都要从dashboard 上找到.
* Integration ID = Placement ID = Zone ID <br> 在一些旧的 API 中, Placement ID 使用了 Zone ID 这个名字. 在现在的开发者控制台上, 它在每个广告位(Placement)下边, 也叫作 Integration ID.

## Unity Ads SDKs
如果您使用Unity引擎之外的框架或其他引擎开发游戏, 那么可以使用iOS或者Android平台的SDK进行原生的集成:

  * [iOS集成指南][3]
  * [Android集成指南][4]

## Unity Ads in Unity

如果您在使用Unity开发游戏, 可以参考 [Unity集成指南][5].

在Unity编辑器中, 有2种方式可以集成Unity Ads:

* [使用 Services Window (Unity 5.2及以上)][6]
* [使用 Asset Package (Unity 4.3及以上)][7]
* 
自从Unity 5.2发布后, Unity Ads API已经作为引擎的一部分集成到了Unity Editor里. 这样做最大的好处是设置和初始化变得简单多了, 可以让开发者更快速的在Unity里边用起来.

如果您使用的是Unity 5.2之前的版本, 您需要使用unity的asset package来导入Unity Ads的库, 并且注意最低只支持到Unity 4.3.

## Resources

需要更多资源诸如demo, 下载链接, 支持等, 请移步至 [资源页][8] .


[1]: design-guide
[2]: ../account-migration-notice
[3]: integration-guide-ios
[4]: integration-guide-android
[5]: integration-guide-unity
[6]: integration-guide-unity#using-the-services-window
[7]: integration-guide-unity#using-the-asset-package
[8]: http://unityads.unity3d.com/help/help/resources
[101]: https://id.unity.com
[102]: http://unityads.unity3d.com/admin
