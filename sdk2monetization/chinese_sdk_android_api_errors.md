Unity Ads SDK 2.0 - Errors
==========================

`UnityAds.UnityAdsError`迭代器用来描述Unity Ads可能产生的错误. 这些错误通常由`IUnityAdsListener`的实现汇报出来.

## UnityAds.UnityAdsError

public enum **UnityAdsError**

| 迭代常量 | 说明 |
| ----- | ----------- |
| `NOT_INITIALIZED` | 在 Unity Ads 初始化完成前尝试显示(show)广告. |
| `INITIALIZE_FAILED` | 一些条件造成Unity Ads不能成功初始化. |
| `INVALID_ARGUMENT` | 向 Unity Ads API 中传入了不支持的参数. |
| `VIDEO_PLAYER_ERROR` | 视频播放时候出错. |
| `INIT_SANITY_CHECK_FAIL` | 设备环境校验失败. Unity Ads 就会不工作了(_Unity Ads will not function)_. |
| `AD_BLOCKER_DETECTED` | 广告拦截功能/服务正在运行. Unity Ads 就会不工作了(_Unity Ads will not function)_. |
| `FILE_IO_ERROR` | 尝试写入设备存储区域时候出错. |
| `DEVICE_ID_ERROR` | 设备ID没找到或者不合法. Unity Ads 就会不工作了(_Unity Ads will not function)_. |
| `SHOW_ERROR` | 尝试播放(show)广告失败. |
| `INTERNAL_ERROR` | 其他内部错误. |
