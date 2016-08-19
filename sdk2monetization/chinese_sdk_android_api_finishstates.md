Unity Ads SDK 2.0 - Finish States
=================================

`UnityAds.FinishState`迭代器描述了描述了广告显示结果的状态. 广告显示结果的值用于在广告关闭时传入[`onUnityAdsFinish`][1]回调方法(callback).

## UnityAds.FinishState

public enum **FinishState**

| 迭代常量 | 描述 |
| ----- | ----------- |
| `ERROR` | 出现错误导致广告不能展示. |
| `COMPLETED` | 直到视频播放完成, 广告既没有被跳过, 也没有出错. |
| `SKIPPED` | 视频在结束前被跳过了. |


[1]:sdk_android_api_reference/#iunityadslisteneronunityadsfinish
