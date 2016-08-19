Unity Ads SDK 2.0 - Errors
==========================

`UnityAdsError` 迭代器用来描述Unity Ads可能产生的错误. 错误会在`UnityAdsDelegate`的实现中报出.

| 迭代常量 | 描述 |
| ----- | ----------- |
| `kUnityAdsErrorNotInitialized` | 在 Unity Ads 初始化完成前尝试显示(show)广告. |
| `kUnityAdsErrorInitializedFailed` | 一些条件造成Unity Ads不能成功初始化. |
| `kUnityAdsErrorInvalidArgument` | 向 Unity Ads API 中传入了不支持的参数. |
| `kUnityAdsErrorVideoPlayerError` | 视频播放时候出错. |
| `kUnityAdsErrorInitSanityCheckFail` | 设备环境校验失败. Unity Ads 就会不工作了(_Unity Ads will not function)_. |
| `kUnityAdsErrorAdBlockerDetected` | 广告拦截功能正在运行. Unity Ads 就会不工作了(_Unity Ads will not function)_. |
| `kUnityAdsErrorFileIoError` | 尝试写入设备存储区域时候出错. |
| `kUnityAdsErrorDeviceIdError` | 设备ID没找到或者不合法. Unity Ads 就会不工作了(_Unity Ads will not function)_. |
| `kUnityAdsErrorShowError` | 尝试播放(show)广告失败. |
| `kUnityAdsErrorInternalError` | 其他内部错误. |
