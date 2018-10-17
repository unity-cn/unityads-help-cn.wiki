# 变现数据分析

## 介绍

Unity Ads 提供了强大的数据报表工具以帮助您分析您的游戏变现表现。您可以使用如下三种方式获取广告数据：

* 在Unity Ads 后台下载 [CSV格式的原始数据](#raw-CSV-data)  
* 在Unity Ads 后台配置 [自动发送数据报表](#auto-report)
* 使用 [变现统计API](#stats-api) 获取数据

<a name="raw-CSV-data"></a>
## 下载CSV原始数据

如需下载组织 Organization 的CSV格式广告数据：

1. 访问 [Unity Ads后台][1] > **Ad Data Export** > **Email & SCV** 。
2. 在页面下方的**下载CSV格式的原始数据**中配置报表: 
	* 时间范围
	* 分割依据 （运行平台，国家，广告位）
	* 报表明细 （天，周，总体）
3. 点击**下载**生成报表。  

<img src="https://github.com/unity-cn/unityads-help-cn/wiki/images/201810_DownloadRawCSV.png" height="400">  

 

<a name="auto-report"></a>
## 配置自动发送报表

如需定期自动发送广告数据：  

1. 访问 [Unity Ads后台][1] > **Ad Data Export** > **Email & SCV** 。
2. 点击**创建新报表**。  
3. 在弹出的窗口中填写报表名称、数据分割依据（按国家、广告位或运行平台）及报表时间粒度，然后选择数据报表发送频率以及邮箱（如有多个请按英文逗号(,)分割）在创建页面中配置报表: 
	* 名字
	* 项目或游戏
	* 分割依据 （运行平台，国家，广告位）
	* 解析率 （天，小时，总体）
	* 频率 （天，周，月）
	* 电子邮件 （支持多个接收人，用英文逗号`,`分隔开）
3. 点击**保存**。  

<img src="https://github.com/unity-cn/unityads-help-cn/wiki/images/ConfigureAutomatedReport.png" height="400">  



<a name="stats-api"></a>
## 变现统计API  

开发者可以使用 变现统计API 通过**程序化**的方式直接拉取CSV格式广告数据，这些数据和在 [Unity Ads后台][1]广告报表中使用的数据相同，一般为有自己报表系统的开发者所采用。 

使用统计API分2个阶段:

1. 用户发起一个 **GET** 请求到验证服务器, 验证通过后服务器会返回一个302的重定向消息，消息里会包含访问统计服务器的最终链接.
2. 用户发起一个 **GET** 请求到上面收到的统计服务器链接, 统计服务器在返回消息的 **body** 中包含用户请求的CSV格式的数据.  

### 验证  
<a name="api-key"></a>
使用 统计API 需要 API Key, 可以在开发者后台找到：

1. 访问 [Unity Ads后台][1] > **Ad Data Export** > **API Access** 。
2. 复制**数据统计API**下的API key。  

<img src="https://github.com/unity-cn/unityads-help-cn/wiki/images/201810_StatsAPIKey.png">  
 
您必须要在验证**GET**请求中使用`apikey`参数传入API key.

成功完成验证后, 服务器会返回一个`HTTP 302`重定向消息，消息的 `Location` HTTP Header里包含了统计数据的目标地址. 

重定向URL可以拿到广告数据，普遍的HTTP client都支持这个标准的HTTP请求行为。例如，在控制台输入如下命令可以直接请求到广告数据：  

`curl -L "https://gameads-admin.applifier.com/stats/monetization-api?apikey=APIKEY" `  

访问统计服务器，您必须使用一个合法的URL签名。如果签名验证失败, 统计服务器会返回一个 `HTTP/1.1 200 OK` header 和 body包含如下报错内容的信息：  

```
{"error":"Authentication error","responseCode":500,"status":"error"}
```  

### 请求格式

变现统计API 请求格式如下:  

```
http://gameads-admin.applifier.com/stats/monetization-api?apikey=<apikey>&fields=<fields>[&splitBy=<splitbyfields>][&scale=<scale>][&start=<startDate>][&end=<endDate>][&sourceIds=<sourceIds>]
```
举个例子：  

```
curl -L "https://gameads-admin.applifier.com/stats/monetization-api?apikey=a0db655ac99b68cb4d1835e878e06473277dd061782dbeec813cb3b14cb723ee&splitBy=zone,country&fields=adrequests,available,views,revenue&start=2016-01-01&end=2016-10-01&scale=day&sourceIds=1003843" > ~/Desktop/UnityAdsMonetization.csv
``` 
 
### 请求参数  

变现统计API 各项请求参数的描述如下:   

请求参数  | 参数描述
------------- | -------------
`<apikey>`  | 从开发者后台获取的 [API Key](#api-key)
`<fields>`  | 广告数据报表的列，参数值以英文逗号`,`分隔 <br><br> *  `adrequests`<br> * `available`<br> * `started`<br> * `views`<br> * `revenue`<br> * `platform`<br> * `all`<br><br> **提示：** <br> 如果您不填任何值，`<fields>`的默认值为`all`。 关于每个值的含义，请参考[Unity Ads变现数据解析](#ads-metrics)。
`<splitbyfields>`  | 用于处理广告数据报表的行，参数值以英文逗号`,`分隔 <br><br>  *  `source`<br> * `zone`<br> * `country`<br><br> **提示：** <br> 如果您不填任何值，`<splitbyfields>`的默认值为`country`，如果您不想要分割数据，请使用 `splitbyfields=none`。 <br> `source`代表按游戏；`zone`代表按广告位。
`<scale>`  | 按时间分割数据。 每天以 00:00 UTC 作为分割。<br><br>  *  `hour`<br>*  `day`<br>*  `week`<br>*  `month`<br>*  `quarter`<br>*  `year`<br>*  `all`<br><br> **提示：** <br> 如果您不填任何值，`<scale>`的默认值为`day`; 如果您不需要以时间分割数据，请使用 `all`。 
`<start>` 和 `<end>`  | 数据开始和结束时间 <br><br> **提示：** <br> 如果不填写不填任何值，`<start>`默认为`-7`，`<end>`默认为`0`，即为过去一周。<br> 负数代表当前日期之前的时间(比如 `start=-7` 代表7天前)。<br> 日期使用 **ISO** 格式 `YYYY-MM-DDTHH:mm:ss:sssZ` (比如 `2017-12-17T14:00:00.000Z`)。<br> 开始和结束之间会被进位到下一个整时(比如, `14:00:05.000Z` 会被进位成 `15:00:00.000Z`)。<br> 如果您使用了 `<scale>=day`和非午夜0点的 `<start>` & `<end>` ，则数据报表仍可能会以小时而不是天显示数据. 
`<sourceIds>`  | 用于筛选数据，参数值为 Unity Game ID，使用英文逗号`,`分隔参数值 <br><br> **提示：** <br> 如果您不填任何值，默认会返回组织下所有项目的广告数据。指定 Unity Game ID可以只获取该游戏该平台的广告数据。(比如 `sourceIds=1003843`)  

**注意：**  
使用多个维度分割数据会导致CSV数据文件过大，如果服务器无法在60秒内完成数据处理，就会因为请求超时而失败。因此，我们建议您根据需要合理选取分割维度。  

如果有任何关于数据分析API的其他疑问，请联系[Unity Ads支持][2]。  



<a name="ads-metrics"></a>
## Unity Ads变现数据解析

### # 广告术语

#### Ad request
游戏客户端在SDK初始化阶段向Unity Ads服务器发送**广告请求（Ad request）**。如果服务器存在**可用广告（available）**，则下发给客户端，客户端缓存广告等待被展示。当玩家观看广告时，游戏客户端会请求新广告。

#### Ad start（即 Impression）
当广告开始播放即为一次**ad start**，也就是通常所说的**广告展示（Impression）**。游戏中广告展示的数量和质量将会决定您的广告收益。

#### Available
收到广告请求时，Unity Ads服务器成功返回一个**可用广告（available）**。

#### eCPM (Effective Cost per Mile)
**eCPM**是指千次展示 **Impressions** 所产生的平均广告收益。该值取决于游戏所展示广告的价格和转化表现，您可以将 eCPM 作为广告主对您游戏广告位价值定位的参考依据。

#### Fill rate（填充率）
**Fill rate** = **available** / **Ad request**。Unity Ads的平均填充率通常在95%以上，但某些因素如地域和个别玩家设置可能或影响填充率。

#### Impressions（广告展示，即Ad start）
**展示**表示客户端播放过的广告数量，在视频开始播放时计数。广告展示可以转化为收入，但这取决于广告展示的质量。请参考[数据分析](#interpret-data)部分。

#### Views（播放完毕）
玩家完整观看完广告会记为一次view。  

---

<a name="interpret-data"></a>
### # 数据分析
下面介绍一些数据报表中的现象及可能的原因。

#### 有展示却没有Ad request
这是因为Ad request是采样数据，每次播放视频记为一次展示，但只有每第23个请求才会被采样到数据报表中。

#### eCPM过低
eCPM反映了游戏广告展示的数量及质量，您可以优化广告设计及市场推广来提高eCPM。玩家与广告交互所产生的收益由低到高分别为：

1. 观看广告（玩家点击并开始观看视频）
2. 完整观看广告（玩家完整看完整个视频）
3. 点击（玩家点击广告并跳转至下载页面）
4. 安装（玩家下载并安装广告中的应用）

您可以查阅[视频广告设计指南](Unity视频广告设计指南)了解更多广告设计案例。

#### Impressions与Ad requests比率过低
Impressions与Ad requests比率过低表示广告初始化的次数大于广告展示次数。SDK初始化时会有一次Ad request，之后在玩家观看广告后才会进行下一次请求。如果玩家从未看过广告，可尝试按照以下方式调整广告设计：

* 将广告位设计得更加明显，更容易被玩家注意到
* 为玩家提供更具吸引力的游戏内奖励

请查阅[视频广告设计指南](Unity视频广告设计指南)了解更多广告设计案例。

#### 数据报告为空（没有ad requests、starts及views）
请确保Ads后台开启了广告状态，并且使用正确的Game ID。

[1]:https://operate.dashboard.unity3d.com/
[2]:unityads-support@unity3d.com
