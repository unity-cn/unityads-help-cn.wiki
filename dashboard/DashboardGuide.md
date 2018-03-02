# Unity Ads 后台简介

## 介绍

[开发者后台的Monetization页面](https://operate.dashboard.unity3d.com/)用于管理所有启用广告服务的Unity项目。您可以在此后台管理项目设置、添加测试设备，以及分析数据报表来优化广告盈利。

## 主要功能

从项目列表中选定某个启用了广告服务的Unity项目后，就可以查看Unity Ads后台的主要功能。

### 数据统计（Statistics）

数据统计（Statistics）页面提供自动发送数据报表的功能，您可以根据数据报表来分析广告性能并优化盈利。想了解更多关于数据报表的信息，请您查看[变现数据报表](MonetizationStatistics)。

### 平台（Platforms）

**平台（Platforms）**页面包含各个应用商店的**Game ID**，在[游戏中集成Unity Ads](https://oc.unity3d.com/index.php/s/iH9bsF74maiBgeh)时需要使用Game ID。选择某个平台后会看到该平台的**广告位（Placements）**列表，广告位对于集成Unity Ads至关重要，想了解更多关于Placement的信息，请您查看[广告位与广告过滤](PlacementsAndFilters)。

<a name="app-store"></a>
#### 应用商店（非必填）

点击**添加应用商店**可将Game ID链接至已发布至应用商店的游戏，链接成功后将会在后台显示您的游戏图标，而非默认的Google Play或App Store图标。

**注意**：该设置并不影响游戏中的广告展示及收益。

绑定Google Play平台的游戏需要输入**bundleID**，您可以在应用商店链接中查看bundleID，如下图蓝色高亮区域所示：

![](https://github.com/unity-cn/unityads-help-cn/wiki/images/GoogleBundleID.png)

绑定App Store平台的游戏需要输入应用商店链接中的**storeID**，如下图蓝色高亮区域所示：

![](https://github.com/unity-cn/unityads-help-cn/wiki/images/AppleStoreID.png)

**注意**：如果您的游戏才发布不久，可能需要过一段时间才能被搜索到。

### 设置（Settings）

**设置（Settings）**包含您的**Project ID**以及[COPPA](https://en.wikipedia.org/wiki/Children%27s_Online_Privacy_Protection_Act)设置。

### 集成指南（Instructions）

集成指南（Instructions）包含快速安装Unity Ads SDK并集成至游戏的教程资源。

## 项目（Projects）

在开发者控制台中点击**Operate**标签，即可打开Unity Ads后台。

**注意**：您也可以从Unity编辑器中直接访问Unity Ads后台，打开Services窗口 (**Window** > **Services**)，依次点击**Ads** > **Go to Dashboard**即可。

在项目列表中选定项目后，可以查看该项目的[广告位(Placements)](PlacementsAndFilters)以及[数据报表(Statistics)](MonetizationStatistics)。您可以随时点击项目名称上方的箭头返回项目列表，或在下拉列表中查看其它项目。

![](https://github.com/unity-cn/unityads-help-cn/wiki/images/DashNavigation.png)

### 管理项目

#### 添加项目

在开发者控制台中点击**Projects**标签会显示已经启用广告服务的Unity项目列表，以及其Project ID与支持平台。

##### 为已有项目启用广告服务

Unity Ads后台可在现有项目中开启广告服务，从下拉列表中选择组织中未开启广告服务的项目，可以看到**为现有项目开启UnityAds**。

根据实际需求选择适当的平台（App Store 或 Google Play），然后依次添加各平台的应用商店信息，如果游戏未发布，则勾选**这个游戏还没发布**。

如果您的游戏在美国发行，且受众为13岁以下的儿童，请确保勾选儿童在线隐私保护法（COPPA）设置。

##### 新建广告项目

请按照以下步骤新建项目并启用广告：

1. 在**项目列表（Projects）**页面，选择**添加新项目**。
2. 点击**创建新项目并开启Unity Ads**，然后输入项目名称。
![](https://github.com/unity-cn/unityads-help-cn/wiki/images/NewAdsProject.png)

3. 选择项目发行的平台（Apple App Store 或 Google Play）。如果项目仍在开发中，可以勾选**这个游戏还没发布**。如果已发布，则输入游戏在应用商店的ID来查找游戏，更多信息请查看[应用商店](#app-store)。
![](https://github.com/unity-cn/unityads-help-cn/wiki/images/EditPlatforms.png)

#### 编辑项目

想要编辑项目或者[将其切换至其它组织](https://support.unity3d.com/hc/zh-cn/articles/213524303-%E5%A6%82%E4%BD%95%E5%B0%86%E9%A1%B9%E7%9B%AE%E5%88%87%E6%8D%A2%E8%87%B3%E5%85%B6%E5%AE%83%E7%BB%84%E7%BB%87-)，请访问开发者控制台的**Develop**标签，然后选择左侧菜单中的**Settings** > **General**进行编辑。

**注意**：该设置会影响项目中启用的所有服务，在进行编辑之前请先仔细确认。

#### 归档项目

请查看[此文章](https://support.unity3d.com/hc/zh-cn/articles/115000075126-%E5%A6%82%E4%BD%95%E5%BD%92%E6%A1%A3%E9%A1%B9%E7%9B%AE-)了解如何归档旧项目，以及如何查看并恢复已归档项目。

### 测试设备

#### 添加测试设备

您可以将iOS、Android手机或平板添加为测试设备来测试Unity Ads集成是否成功，在测试设备上观看广告不会产生收益。

添加测试设备步骤如下：

1. 打开开发者控制台的[Operate标签](https://operate.dashboard.unity3d.com/)，点击左侧菜单中的**Test Devices**。
2. 在第一个框中输入设备名称。
3. 在第二个框中输入设备的**IDFA(广告ID)**。想了解更多关于IDFA的信息，请您查看[此文章](https://www.mparticle.com/how-to-find-your-mobile-device-identifiers/)。
![](https://github.com/unity-cn/unityads-help-cn/wiki/images/RegisterTestDevice.png)

