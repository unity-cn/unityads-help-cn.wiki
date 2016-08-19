Unity Ads SDK 2.0 - Android API Reference
=========================================

Unity Ads SDK 2.0 的 Android 公开(public) API .

## Contents

- [UnityAds Class](#unityads-class)
  - Enumerations
  - Static Methods
    - [UnityAds.getDebugMode](#unityadsgetdebugmode)
	- [UnityAds.getListener](#unityadsgetlistener)
	- [UnityAds.getPlacementState](#unityadsgetplacementstate)
	- [UnityAds.getVersion](#unityadsgetversion)
	- [UnityAds.initialize](#unityadsinitialize)
	- [UnityAds.isInitialized](#unityadsisinitialized)
	- [UnityAds.isReady](#unityadsisready)
	- [UnityAds.isSupported](#unityadsissupported)
	- [UnityAds.setDebugMode](#unityadssetdebugmode)
	- [UnityAds.setListener](#unityadssetlistener)
	- [UnityAds.show](#unityadsshow)
- [IUnityAdsListener Interface](#iunityadslistener-interface)
  - Callback Methods
    - [IUnityAdsListener.onUnityAdsError](#iunityadslisteneronunityadserror)
	- [IUnityAdsListener.onUnityAdsFinish](#iunityadslisteneronunityadsfinish)
	- [IUnityAdsListener.onUnityAdsReady](#iunityadslisteneronunityadsready)
	- [IUnityAdsListener.onUnityAdsStart](#iunityadslisteneronunityadsstart)

---
## UnityAds Class

### Enumerations

以下几个是`UnityAds`支持的几个迭代器.

- [UnityAds.FinishState](sdk_android_api_finishstates)
- [UnityAds.PlacementState](sdk_android_api_placementstates)
- [UnityAds.UnityAdsError](sdk_android_api_errors)

[⇧ Back to top](#contents)

### Static Methods

#### UnityAds.getDebugMode

public static boolean **getDebugMode**();

如果 Debug Mode 开启则返回`true`.

[⇧ Back to top](#contents)

#### UnityAds.getListener

public static IUnityAdsListener **getListener**();

返回当前指定(assign)的 Unity Ads 监听器(listener).

See [IUnityAdsListener](#iunityadslistener-interface).

[⇧ Back to top](#contents)

#### UnityAds.getPlacementState

public static PlacementState **getPlacementState**();  
public static PlacementState **getPlacementState**(String **placementId**);

返回指定广告位(ad placement)的状态, 如果没有显式指定, 则当做查询默认(_default_)广告位.

| 参数 | 描述 |
| --------- | ----------- |
| `placementId` | 可以在[Unity Ads dashboard][1]上找到. |

See [UnityAds.PlacementState](#unityadsplacementstate).

[⇧ Back to top](#contents)

#### UnityAds.getVersion

public static String **getVersion**();

返回字符串类型的 Unity Ads SDK 版本号

[⇧ Back to top](#contents)

#### UnityAds.initialize

public static void **initialize**(final Activity **activity**, final String **gameId**, final IUnityAdsListener **listener** );  
public static void **initialize**(final Activity **activity**, final String **gameId**, final IUnityAdsListener **listener**, final boolean **testMode**);

使用指定的 Game ID 来初始化 Unity Ads SDK.

| 参数 | 描述 |
| --------- | ----------- |
| `activity` | 当前设置的 Android activity. |
| `gameId` | 当前游戏当前平台的Game ID, 可以在 [Unity Ads dashboard][1] 上找到. |
| `listener` | [IUnityAdsListener](#iunityadslistener-interface)接口的实现实例. |
| `testMode` | 设成 `true` 的话则开启测试模式(test mode). 测试模式默认是关闭的. 测试模式的广告并不会计入统计报告. |

[⇧ Back to top](#contents)

#### UnityAds.isInitialized

public static boolean **isInitialized**();

如果 Unity Ads SDK 初始化完成了则返回`true`.

[⇧ Back to top](#contents)

#### UnityAds.isReady

public static boolean **isReady**();  
public static boolean **isReady**(String **placementId**);

如果指定的广告位准备好显示广告了展示广告, 则返回`true`. 如果没有指定广告位, 则使用默认(_default_)广告位.

| 参数 | 描述 |
| --------- | ----------- |
| `placementId` | 广告位ID. 可以从 [Unity Ads dashboard][1] 上找到. |

[⇧ Back to top](#contents)

#### UnityAds.isSupported

public static boolean **isSupported**();

如果当前设备支持 Unity Ads 则返回`true`. 请在初始化之前使用这个方法.

[⇧ Back to top](#contents)

#### UnityAds.setDebugMode

public static void **setDebugMode**(boolean **debugMode**);

| 参数 | 描述 |
| --------- | ----------- |
| `debugMode` | 如果设置成`true`的话会有很多log, 设成`false`的话log会被减少到最少. |

[⇧ Back to top](#contents)

#### UnityAds.setListener

public static void **setListener**(IUnityAdsListener **listener**);

| 参数 | 描述 |
| --------- | ----------- |
| `listener` | [IUnityAdsListener](#iunityadslistener-interface) 的示例. |

[⇧ Back to top](#contents)

#### UnityAds.show

public static void show(final Activity **activity**);  
public static void show(final Activity **activity**, final String **placementId**);

展示(show)指定广告位的广告, 如果没有指定广告位ID, 则使用默认(_default_)广告位.

广告展示完后, 在广告关闭后[IUnityAdsListener.onUnityAdsFinish](#iunityadslisteneronunityadsfinish) 会被调用. 这个回调方法是用来给玩家提供奖励(reward)的.

| 参数 | 描述 |
| --------- | ----------- |
| `activity` | 当前注册的 Android activity. |
| `placementId` | 广告位ID. 可以从 [Unity Ads dashboard][1] 上找到. |

[⇧ Back to top](#contents)


---
## IUnityAdsListener Interface

### Callback Methods

#### IUnityAdsListener.onUnityAdsError
void **onUnityAdsError**(UnityAds.UnityAdsError **error**, String **message**);

除了log之外, Unity Ads 出错的时候也会调用这个方法. 这个方法可以用于统计错误发生的情况等.

| 参数 | 描述 |
| --------- | ----------- |
| `error` | 发生的错误常量. 参见 [UnityAds.UnityAdsError](#unityadsunityadserror). |
| `message` | 一段对发生的错误的描述. |


[⇧ Back to top](#contents)

#### IUnityAdsListener.onUnityAdsFinish

void **onUnityAdsFinish**(String **placementId**, UnityAds.FinishState **result**);

在广告关闭后, 这个方法会被调用. 任何一个`UnityAds.show`会对应一个`IUnityAdsListener.onUnityAdsFinish`, 即使失败的情况也适用.

| 参数 | 描述 |
| --------- | ----------- |
| `placementId` | 广告位ID. 可以从 [Unity Ads dashboard][1] 上找到. |
| `result` | 广告结束的状况. 参见 [UnityAds.FinishState](#unityadsfinishstate). |


[⇧ Back to top](#contents)

#### IUnityAdsListener.onUnityAdsReady

void **onUnityAdsReady**(String **placementId**);

这个方法会在指定广告位可以(ready)展示广告时候被调用.

| 参数 | 描述 |
| --------- | ----------- |
| `placementId` | 广告位ID, 可以从 [Unity Ads dashboard][1] 找到. |

[⇧ Back to top](#contents)

#### IUnityAdsListener.onUnityAdsStart

void **onUnityAdsStart**(String **placementId**);

这个方法会在视频广告开始播放时被调用.

| 参数 | 描述 |
| --------- | ----------- |
| placementId | 广告位ID. 这个 ID 可以在 [Unity Ads dashboard][1] 上找到. |

_**Note:** If a video fails to start after the call to `UnityAds.show`, this method may not be called. In this case, Unity Ads will skip ahead to call `IUnityAdsListener.onUnityAdsFinish` with a result of `UnityAds.FinishState.ERROR`._

[⇧ Back to top](#contents)


[1]:https://dashboard.unityads.unity3d.com
