Unity Ads SDK 2.0 - Placement States
====================================

`UnityAdsPlacementState`迭代器描述了指定广告位(ad placement)的可用状况. 如果没有明确显式广告位, 那么会检查默认(default)广告位.

| 迭代常量 | 描述 |
| ----- | ----------- |
| `kUnityAdsPlacementStateReady` | 广告可用, 并且可以展示了. |
| `kUnityAdsPlacementStateNotAvailable` | 指定广告位或者默认广告位不可用. 可能的原因包括SDK没初始化完成, 或者这个广告位ID不正确. 想要查看广告位ID, 可以从 [Unity Ads dashboard][1] 上的iOS平台(platform)中列出的广告位来查看. _**Note:** 每个游戏每个平台有它自己的广告位列表. 如果想要在Android和iOS上使用相同ID的广告位, 需要在同一个游戏的2个平台上全都创建过这个广告位才可以._ |
| `kUnityAdsPlacementStateDisabled` | 指定的广告位被关掉(disable)了. 可以从 [Unity Ads dashboard][1] 上更新广告位设置.ement settings can be updated from the [Unity Ads dashboard][1]. |
| `kUnityAdsPlacementStateWaiting` | 指定广告位正在准备好的路上. |
| `kUnityAdsPlacementStateNoFill` | 指定广告位没有广告可用. |

[1]:https://dashboard.unityads.unity3d.com
