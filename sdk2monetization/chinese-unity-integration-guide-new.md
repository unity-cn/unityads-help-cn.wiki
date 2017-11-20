/*  
Title: Unity 编辑器集成指南
Description: A guide to integrating Unity Ads in Unity  
Sort: 11  
*/

这篇指南中包含以下两种在Unity里集成UnityAds的方式。

* 服务窗口（Services Window）方式。
* 资源包（Asset Package）方式。

**大纲**

* 设置 build targets
* 使用Unity Ads
    * 服务窗口（Services Window）方式
    * 资源包（Asset Package）方式
* 展示广告
* 奖励玩家
    * 奖励按钮示例
* 在Dashboard上管理设置

## 设置 build targets

在 [Build Settings window](BuildSettings) 中配置一个支持的平台.

选择 __iOS__ 或者 __Android__, 然后点击 __Switch Platform__.

![The Build Settings window](https://docs.unity3d.com/uploads/Main/BuildTargets.png "The Build Settings window")

## 使用Unity Ads

使用Services Window或者Asset Package的方式及城市，所需的步骤略微有些不同。

### 服务窗口（Services Window）方式
开启广告服务的前提是项目关联了（已有或新建）的Unity服务项目。详细步骤请参考 [配置服务（Services）](https://docs.unity3d.com/Manual/SettingUpProjectServices.html). 

Service配置好后，就可以开启Unity Ads了:

1. 在Unity编辑器里开启服务窗口： 选择 __Window__ > __Services__ .
2. 从服务列表里选择 __Ads__ 。
3. 点击开关来开启服务（如图所示）。
4. 如果您的游戏遵从美国儿童隐私保护法，专门为美国13岁以下的儿童定制，请勾选 your product targets children under 13 （一般不需要勾选）, 然后点击继续（__Continue__）。

![Services Window](https://docs.unity3d.com/uploads/Main/ServicesWindow.png)

### 资源包（Asset Package）的方式
在上面使用服务窗口的方法里，由于关联了一个项目，所以它能读取到GameID从而为开发者进行初始化。使用Asset Package时，与Service Window唯一的区别是需要在源代码中传入GameID对UnityAds进行初始化。

**获得GameID**

1. 在浏览器中打开 [UnityAds开发者操作台](https://operate.dashboard.unity3d.com/organizations/12369529519373/projects), 选择已有的项目或者新建一个项目.

2. 选择一个平台 (iOS, Android, or both).
 
![Select your platform](https://docs.unity3d.com/uploads/Main/SelectPlatforms.png)

3. 您可以看到每个平台所对应的 `Game ID` 。同一个游戏，您可能想要发布到不同的平台，每个平台会对应一个Game ID。

![Locate your Game ID](https://docs.unity3d.com/uploads/Main/CopyGameID.png)

> 更详细的如何创建和管理项目及平台，请参见[中文文档](https://github.com/unity-cn/unityads-help-cn/wiki)中的《后台操作手册》

**初始化Unity Ads**


使用前面取得的Game ID 初始化Unity Ads, `gameId`: <br/>

  ```
      Advertisement.Initialize(string gameId)
  ```

**注意**: 通常需要尽早初始化UnityAds。比如在一个Start()方法里。

## 展示广告


1. 声明使用Unity Ads命名空间, `UnityEngine.Advertisements`t (详见 [UnityEngine.Advertisements](https://docs.unity3d.com/ScriptReference/Advertisements.Advertisement.html) ): <br/>
    ​    
    ```
        using UnityEngine.Advertisements;
    ```

2. 调用 `Show()` 展示一个视频广告 <br/> 

    ```
    Advertisement.Show()
    ```

## 对看完视频的玩家给予奖励

对看完视频的玩家给与奖励，可以提高玩家的参与度，从而带来更高的收入。比如可以奖励游戏内货币，消费品，更多生命，或者经验翻倍等。

使用ShowOptions的resultCallback属性来在展示视频的时候挂接一个callback方法。需要确保检查`ShowResult.Finished`以确保奖励在玩家观看完整视频后才被给与。

1. 在脚本里，添加一个callback处理方法HandleShowResult。
2. 把配置号resultCallback的ShowOptions传入 `Show()`方法。

**注意**: 在调用Show()的时候，可以传入指定的PlacementID，关于Placement的详细信息，请见[Unity Ads documentation](https://unityads.unity3d.com/help/monetization/placements)。

```cs
void ShowRewardedVideo ()
{
    ShowOptions options = new ShowOptions();
	options.resultCallback = HandleShowResult;
	
	Advertisement.Show(options);
}

void HandleShowResult (ShowResult result)
{
	if(result == ShowResult.Finished) {
		Debug.Log("Video completed - Offer a reward to the player");
		
	}else if(result == ShowResult.Skipped) {
		Debug.LogWarning("Video was skipped - Do NOT reward the player");
		
	}else if(result == ShowResult.Failed) {
		Debug.LogError("Video failed to show");
	}
}
```

### 一个奖励视频广告的按钮示例

使用下面代码来创建一个奖励视频广告的按钮。在有广告加载好的时候，点击这个按钮会展示一个视频广告。

1. 选择 __Game Object__ > __UI__ > __Button__ 在您的 [Scene](https://docs.unity3d.com/Manual/UsingTheSceneView.html)里添加一个按钮。
2. 选择刚刚添加的这个按钮，为其添加一个脚本组件，在 [Inspector](https://docs.unity3d.com/Manual/UsingTheInspector.html)中，, 选择  __Add Component__ > __New Script__ 。
3. [Open the script](https://docs.unity3d.com/Manual/CreatingAndUsingScripts.html) 添加如下代码 <br/> 

``` cs
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Advertisements;

//---------- ONLY NECESSARY FOR ASSET PACKAGE INTEGRATION: ----------//

#if UNITY_IOS
private string gameId = "1486551";
#elif UNITY_ANDROID
private string gameId = "1486550";
#endif

//-------------------------------------------------------------------//

[RequireComponent(typeof(Button))]
public class UnityAdsButton : MonoBehaviour
{
    Button m_Button;

    public string placementId = "rewardedVideo";

    void Start ()
    {	
        m_Button = GetComponent<Button>();
        if (m_Button) m_Button.onClick.AddListener(ShowAd);

        if (Advertisement.isSupported) {
            Advertisement.Initialize (gameId, true);
        }

        //---------- ONLY NECESSARY FOR ASSET PACKAGE INTEGRATION: ----------//

        if (Advertisement.isSupported) {
            Advertisement.Initialize (gameId, true);
        }

        //-------------------------------------------------------------------//

    }

    void Update ()
    {
        if (m_Button) m_Button.interactable = Advertisement.IsReady(placementId);
    }

    void ShowAd ()
    {
        ShowOptions options = new ShowOptions();
        options.resultCallback = HandleShowResult;

        Advertisement.Show(placementId, options);
    }

    void HandleShowResult (ShowResult result)
    {
        if(result == ShowResult.Finished) {
        Debug.Log("Video completed - Offer a reward to the player");

        }else if(result == ShowResult.Skipped) {
            Debug.LogWarning("Video was skipped - Do NOT reward the player");

        }else if(result == ShowResult.Failed) {
            Debug.LogError("Video failed to show");
        }
    }
}
```

4. 在UnityEditor里点击 __Play__ 来测试是否集成成功。

-------------------------------------------------------------------------

## 在开发者控制台上管理Unity Ads的设置

在Unity Ads的开发者控制台上,可以针对平台,以及广告位层面调整一些设置。

1. 在浏览器里打开 [Unity Ads Dashboard](https://dashboard.unityads.unity3d.com/), 选择您想要查看或者修改的游戏项目. 

    ![Unity Ads Dashboard with project selection highlighted](https://docs.unity3d.com/uploads/Main/DashSelectProject.png "Unity Ads Dashboard with project selection highlighted")

2. 选择想要修改的平台 (iOS 或者 Android). 

    ![Unity Ads Dashboard with platform selection highlighted](https://docs.unity3d.com/uploads/Main/DashSelectStore.png "Unity Ads Dashboard with platform selection highlighted")

3. 选择编辑一个广告位. (参见 [Unity Ads documentation](https://unityads.unity3d.com/help/monetization/placements).)

    ![Unity Ads Dashboard showing placement information](https://docs.unity3d.com/uploads/Main/DashSelectPlacement.png "Unity Ads Dashboard showing placement information")
