## eCPM Targets是什么？



![img](https://lh3.googleusercontent.com/fg-kxd75wJ6oQ4olB4W2sXw9PDd4R-kW6FibIhuG3Or1s2hmXKX1GdAzdci-pNbg_em2C2MVWuGRFBPNGhRnqn-uyzsw0vm6cqaDeJJnv3iabQkSvm-eIEAvRk8XuG-IoRMr2cWY) 



**eCPM** 是您的游戏从广告主那里获得的每千次展示的平均价格。设置有效每千次展示费用底价时，Unity将会设定底价为展示位置的目标价格，并进行优化以提供尽可能高的填充率。

**重要提示：** 尽管这可以帮助您提升eCPM，但设置底价将限制广告派量，并可能影响您的总收入。较高的eCPM将导致较低的填充率并可能减少收入。

## 如何使用？

客户使用后台界面按应用商店，地区和广告位/层级来设置eCPM底价。

要设置新的底价，请点击Add eCPM Pricing。

![img](https://lh5.googleusercontent.com/Bn7WNlVTr03PnkCmYXXQAfIsZGJHSS-McY_xTSgpK5I11Yo9w0FFdyAiufdFZ-lxAJqcp3Sg4YUAaEAnVRLZieGM3WibR8iRqjM-jIFEcefJUWj4YIAmqZnhggXD5HzmZWySnW2t)



在创建对话框中，选定以下内容： 

**平台（Platform）：** 选择一个或多个目标平台（iOS和/或Android）。选择两者将同时为这两个平台创建底价。

**展示位置（Placement）：** 从下拉菜单选择要定设置底价的广告位/层级 。有关更多信息，请参见关于[广告位](https://unityads.unity3d.com/help/monetization/placements)的文档。

**地理位置定位（Geo Target）：** 选择要设置底价的国家/地区。默认设置（全球）包括所有国家。您可以从[Geo Collections](https://confluence.unity3d.com/display/ACS/Geo+Collections)（推荐）中选择，或手动选择要包含的国家/地区。至少需要一个国家/地区才能添加底价。



![img](https://lh5.googleusercontent.com/OILaoX_AfyW4WkHvNrHOp-bLXETfubDlCBgSNtRcLfv2YT-rBCE7PwkRxdZ7PeFHusLaXx4bQb5rAcEF0XvLS-LsP5TKKb7MS8Lw7Adp1DtdZzz0NYSsacskWdT5vbkJHmFCO6Jx)

单击“Additional eCPM Pricing ”以添加更多国家/地区的底价（请参见下面的示例）。



   ![img](https://lh4.googleusercontent.com/u7PP4ANNw-Kjc55CF9_GvOEVDNgFz6p9ffctNGd28rSYvsfhVOPrBkE-ZgBoeshKZmlCg6c7kbRO7G2pTcTyN4NXY0nfm7GAOnOBlxmZfiHMO6wSH19DSsBPdCxq1wBVfL-YaNah)



 如何在其余所有国家/地区（除了已经有针对特定国家/地区的目标国家之外）设置平均底价？

选择 "Global" 做geo-target 

![img](https://lh3.googleusercontent.com/TYk7uNqreAOuVpeO2bkuuu0gzCvKTTpQodnB1x2yNAcbrs_iZ7LNJn2P8Y7A7jjSKXUQVN33DYwxaXZFNI9gbH5roM6h-xH5_L4QmRP-YDHY-gafZqpNrbj9XTZVt89_1lhB2cVU)



如果你看到以下提示：

![img](https://lh6.googleusercontent.com/YeCn-LdfkS9UpBphg6oy3OV0_nLJ90Vc9YrL0ZdNEp5bVAYBwy3x73ybBnW5UnYk51-rhcP9M12HjitSOjmy204EMB5RsPoq7xuuZ9o24FDri_ofKqDS3vQI10bwKzre78TiQTWQ)

这意味着 global target适用于所有国家，包括已经有特定国家目标的国家。 



## 它是如何工作的？

后台不能设置低于0.10美分的底价。 

底价根据以下层次结构来安排。一般的规则是，越精细的条件有越高的优先级。

 a. 特定广告位

b. 特定国家/地区（使用Geo-Collection或通过选择单个/多个国家/地区）

c. 全球 ![img](https://lh3.googleusercontent.com/4LUFrIBF4Nw4htarjtEc41M8Muny-m-u0AZ5c1jzPgRMAIaHVoHQbvqCZSWwGnCdFmSuSK_OLaaOnN4TXZPPyWIxcGMvEVXzVj-Sxiy7yGTb7scEDYlat6xnSV9mF57rlbYIVoQ5)

**单个广告位/层级：**

- 特定国家底价

  - 设置广告位/层级会达到指定国家/地区的底价。 （使用Geo-Collection或通过选择单个/多个国家/地区）

  + 举例
    + 在印度，placement 1的底价设置为$ 5 。印度placement 1的表现将达到$ 5美元的ECPM。
    + 如果placement 1设置了多个特定于国家/地区，则每个国家/地区的ECPM都将达到5美元，无论是通过Geo-Collection还是单独添加。 

+ 全球（ROW）底价
  + 广告位/层级的价格即为所有剩余国家/地区（除已经设置底价的国家/地区外）的平均价格 。（使用Geo-Collection或通过选择单个/多个国家/地区）
  + 例
    + Placement 1的全球底价为$ 5，美国和英国的底价为$ 10。Placement 1的除美国和英国以外的所有国家/地区的平均ECPM为5美元，但这不能保证单个国家的ECPM为5美元。