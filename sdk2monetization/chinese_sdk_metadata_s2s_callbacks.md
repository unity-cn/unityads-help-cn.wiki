Unity Ads SDK 2.0 - Server-to-Server (S2S) Redeem Callbacks
===========================================================

这个指南用于 Unity Ads SDK 2.0 服务器端到服务器端校验回调(server-to-server redeem callbacks). 这个指南只覆盖了 SDK 文档相关部分.

完整的文档请参阅 [Server-to-server (S2S) Redeem Callbacks](http://unityads.unity3d.com/help/monetization/s2s-redeem-callbacks).

想要使用 S2S callbacks, 您需要在展示广告前设置服务器 ID (server ID, `sid`). 这些都是用新的 PlayerMetaData API 类来完成.

Android 例子:

```
    if(UnityAds.isReady()) {
        PlayerMetaData playerMetaData = new PlayerMetaData(context);
        playerMetaData.setServerId("example");
        playerMetaData.commit();

        UnityAds.show(activity);
    }
```

iOS 例子:

```
    if([UnityAds isReady]) {
        id playerMetaData = [[UADSPlayerMetaData alloc] init];
        [playerMetaData setServerId:@"example"];
        [playerMetaData commit];

        [UnityAds show:self];
    }
```
