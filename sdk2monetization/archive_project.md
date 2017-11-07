# 隐藏不需要的Unity Ads项目
==========================

如果您不经意间错误的创建了Unity Ads项目, 或因其他目的有想要隐藏项目的需求, 那么现在(2017年1月9日)可以实现了.

## 隐藏原理

## 如何隐藏

## 查看或者恢复已隐藏的项目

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
