# 广告位与广告过滤

## 介绍

广告位（Placement）可用于在游戏中展示Unity网络中的广告。如何设计广告位完全取决于开发者。[Unity视频广告设计指南](Unity视频广告设计指南)也提供了一些较好的设计案例。您可以在[Unity Ads后台](DashboardGuide)中设置广告位属性。

## 管理广告位

1. 打开开发者控制台的[**Operate**标签](https://operate.dashboard.unity3d.com/)，选择项目。
2. 从左侧菜单中选择需要进行操作的平台。
3. 点击平台后编辑广告位。

### 默认广告位

**广告位**标签页会显示当前项目在当前平台下的所有广告位。新建项目默认会包含两个广告位：

* **Video**，默认允许玩家在广告视频播放5秒后跳过
* **RewardedVideo**，需要玩家主动选择观看广告来获取游戏奖励，且不可跳过

![PlatformPlacementsList](https://github.com/unity-cn/unityads-help-cn/wiki/images/PlatformPlacementsList.png)

Unity Ads通常在游戏的奖励性视频广告位中表现更佳。请查看[Unity视频广告设计指南](Unity视频广告设计指南)了解更多信息。

### 添加广告位

点击**添加广告位**按钮会弹出新建广告位窗口，在该窗口中设置以下属性：

* 勾选**视频不可跳过**设置该广告位展示的视频不能跳过。
* **广告位类别**表示该广告位展示的广告类型，目前仅支持**视频广告**。
* **名字**表示广告位名称。
* **广告位ID**用于在代码中展示或获取广告位，会根据广告位名称自动填充。
* 如果希望广告视频默认没有声音，可以勾选**静音**。
* 如果该广告位为可跳过视频，可以设置**几秒后允许跳过**。

![CreateNewPlacement](https://github.com/unity-cn/unityads-help-cn/wiki/images/CreateNewPlacement.png)

### 编辑广告位

点击广告位右侧的**编辑**按钮即可在弹出窗口中编辑广告位。该过程与新建广告位一致。

**注意**：您不能直接编辑**广告位ID**，而是通过更改**广告位名字**来更改ID。

### 在代码中使用广告位

#### 初始化

在使用Unity Ads之前您必须先初始化。如果在Unity编辑器的Services窗口中启用广告，Ads会自动初始化。如果您是在开发者控制台启用Unity Ads服务，则必须在代码中调用初始化函数来初始化Unity Ads。请查看[Unity Ads集成手册](https://oc.unity3d.com/index.php/s/iH9bsF74maiBgeh)了解更多信息。

#### 在代码中使用广告位

您可以在代码中传入广告位ID来获取该广告位的状态或展示广告视频。例如：

```
// 如果广告位 placementID 准备就绪，则展示广告
if(Advertisement.IsReady(“placementID”))
{
    Advertisement.Show(“placementID”);
}
```

如果不指定广告位ID，Unity Ads会选取后台的默认广告位。例如：

```
// 如果默认广告位准备就绪，则展示广告
if(Advertisement.IsReady())
{
    Advertisement.Show();
}
```

如果是新项目使用上面的代码，会调用默认的“video”广告位ID。

不同平台的使用示例如下：

##### Unity(C#)

```
if(Advertisement.IsReady("placementID")) 
{
    Advertisement.Show("placementID");
}
```
##### iOS (Obj-C)

```
if ([UnityAds isReady]) 
{
    [UnityAds show:self placementId:@"placementID"];
}
```
##### Android (Java)

```
if (UnityAds.isReady()) 
{
    UnityAds.show(this, "placementID");
}
```

## 过滤广告内容

Unity Ads后台可以设置特定的广告过滤机制。步骤如下：

1. 打开开发者控制台的[**Operate**标签](https://operate.dashboard.unity3d.com/)，选择项目。
2. 点击左侧菜单中的**Plaforms**选择需要进行编辑的平台。
3. 点击**内容过滤**打开配置页面，在此选择需要过滤的广告类型，共分为三块：	
	* A) 勾选**游戏分类**下的选项在游戏中屏蔽某类游戏的广告。
	* B) 勾选**其它分类**下的选项在游戏中屏蔽某类应用或某些主题的广告。
	* C) 勾选**排除内容**下的选项来屏蔽特定年龄段的广告。
	
4. 点击**保存**来应用所选定的设置。

![AdContentFilters](../images/AdContentFilters.png)

最佳方式是结合三种过滤类型一起使用。例如，如果您的游戏面向13岁以下的玩家，可以为游戏设置以下过滤类型以降低玩家看到赌博相关内容的可能：

* 游戏分类：赌博游戏
* 其它分类：乐透与赌博
* 排除内容：阻止评级13+的广告

**注意**：过滤广告总是有好处的，但由于它降低了可用广告数量可能会对收益有些影响。想了解更多相关信息，请查看[Unity视频广告设计指南](Unity视频广告设计指南)。

如果您需要屏蔽某个特定的游戏广告，请您联系[Unity Ads支持](unityads-support@unity3d.com)。

## 广告填充率

Unity Ads全球平均填充率高于95%，但在美国及欧洲以外的地区可能会存在广告资源不够丰富的情况。我们建议在展示广告之前，一定要先检查是否有广告可用。

想了解更多关于优化展示的信息，请查看[Unity视频广告设计指南](Unity视频广告设计指南)。如果您希望限制玩家可观看的广告数量，请您联系[Unity Ads支持](unityads-support@unity3d.com)。


