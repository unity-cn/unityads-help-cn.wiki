/*
Title: iOS 14 Publisher Guide
Sort: 100
*/

# 针对 iOS 14 的开发者指南

## iOS 14 准备工作

Apple iOS 14 的发布为广告生态带来了巨大变化。iOS 14 新的隐私政策将于2021年上旬正式生效。在此之前请开发者需要做好准备，以将其对您应用变现的影响降至最低。

## 更新 SDK 至 3.5.1 或更高版本

Unity 建议所有覆盖 iOS 14 用户的开发者立即更新 Unity Ads SDK 至3.5.1或以上版本。3.5.1之前的版本无法准确获取 iOS 14 的设备追踪授权状态，这可能会影响到应用变现效果。

尽管 SDK 3.5.1 修复了之前版本中关于 SKAdNetwork 的问题，我们也明白使用 SKAdNetwork 进行归因的追踪确认流程可能还会不断变化。我们将及时更新 SDK 以确保其所有功能适应最新变化，来帮助开发者获得成功。我们也会及时为开发者分享任何关于 iOS 14 的最新消息与变动。

[点击此处](https://github.com/Unity-Technologies/unity-ads-ios/releases) 查看最新 Unity Ads SDK 版本。[点击此处](https://unity-cn-cdn-prd.unitychina.cn/other/ads/UnityAdsIntegrationManual.pdf) 查看最新的 iOS 集成手册。

## 更新 plist 文件

在 iOS 项目中，Info.plist 就是属性键值对列表，用于配置应用属性信息。该文件需要添加一些广告网络 ID，以便于 Apple 采用 SKAdNetwork 框架进行广告归因。为便于开发者集成，Unity 为大家提供了包含所有广告主 SKAdNetworkID 的[最新列表](skadnetworkids)。在集成 SDK 3.5.1 或以上版本之后，添加这些 ID 将帮助您的应用获得更多可信赖广告主的投放资源，从而达到更佳变现效果。

_请注意，请您确保所有 [SKAdNetworkID 列表](skadnetworkids)中的 ID 字段均为小写。否则将无法正常归因。_

## 测试 Apple 授权流程
iOS 14 新的隐私政策将于 2021 年正式生效，Unity为开发者提供插件来测试 iOS 14 相关的API。使用 Unity 引擎开发的游戏将可以直接访问 AppTrackingTransparency 及 SKAdNetwork 相关的API。例如，您可以使用该插件实现用户授权弹窗。

您将可以在 iOS 14 隐私政策生效前测试应用的授权流程与用户体验。

<img src="https://github.com/unity-cn/unityads-help-cn/wiki/images/app-tracking-ios14-screen.png" height="300">   

## Unity 将与您携手并进
这一改变对行业的影响不容忽视，我们也见证了一些开发者对此作出的应对。请放心，Unity 将致力于满足广大开发者与广告主的需求，并提供相应的资源与统计工具来帮助大家评估这项变化带来的影响。

请您持续关注本文档及相关内容，以便及时关注必要的更新。如有必要，我们也将直接邮件通知所有开发者。

## 更多信息

* [User Privacy, App Privacy, and Data Use](https://developer.apple.com/app-store/user-privacy-and-data-use/)
* [SKADNetwork details](https://developer.apple.com/documentation/storekit/skadnetwork)
* [Configuring apps for SKADNetwork](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_the_participating_apps?language=objc)
* [ios14 Privacy Dashboard Tools](https://github.com/Unity-Technologies/unity-ads/wiki/dashboard-guide#ios-privacy-report)