/*
Title: Monetization Stats API  
Sort: 21
*/

Unity Ads 为开发者和广告主提供CSV格式的数据统计API(Statistics API, Stats API). 统计API 可以用来把游戏和广告统计数据抓取开发者自己的系统里. 一种比较常见的做法是做一个自动读取它的功能经常自动把数据取得到自己的系统里.


### 概览
统计API有2个阶段的工作: 首先用户发出一个GET请求进行验证, 当验证通过后会返回一个302的重定向消息. 这个返回里会包含最终统计服务器的链接.
The statistics API works in two stages: First, the user performs a GET request to an authentication server which, after a successful authentication, responds with a 302 HTTP redirect message. This response contains the final URL to the statistics server.
之后, 再发出一个GET请求, 服务器会返回一个body中包含一个CSV格式的消息.

```
Date,Target campaign id,Target name,clicks
2013-02-28 00:00:00,"5065e1f1fdeb285e4d0430ce","Campaign 1",129
2013-02-28 00:00:00,"50ed569d57fe1e324415fbf7","Campaign 2",428
2013-02-28 00:00:00,"50eeb7c39610c9d21c0225cb","Campaign 3",812
2013-02-28 00:00:00,"511e5f7a73452a3363062d5d","Campaign 4",130
...
```

### 验证
想要使用Unity Ads统计API, 首先你要在[开发者控制台(Dashboard)][1]上拿到一个API key.

API key需要放在验证请求URL的 `apikey` HTTP GET 参数值处.
在成功完成验证后, 服务器会返回一个`HTTP 302`重定向消息. 统计数据的目标地址会在这个重定向消息的`Location` HTTP-header里. 真正的数据会在这个`Location`的URL里. 
如果验证失败的话, 会返回一个 `HTTP 500` 的消息, 消息体里包含错误信息.

```
{"error":"Authentication error","responseCode":500,"status":"error"}
```

---

### 请求格式

流量变现统计API 支持以下的请求格式:

```
http://gameads-admin.applifier.com/stats/monetization-api?apikey=<apikey>&fields=<fields>[&splitBy=<splitbyfields>][&scale=<scale>][&start=<startDate>][&end=<endDate>][&sourceIds=<sourceIds>]
```
其中:

- `<apikey>` 是从 [开发者控制台](https://dashboard.unityads.unity3d.com)中拿到的
- `<fields>` 包含逗号隔开的参数列表:
  - adrequests – 从服务器查询的广告数量
  - available – 有多少次的存量
  - offers – offer screen打开了多少次
  - started – 用户开始看了多少次视频
  - views – 用户看完了多少次视频
  - revenue – 赚了多少收入

默认格式是 `all`.

- `<splitbyfields>` 包含了使用逗号分隔开分割域:
 - `source` – 按游戏
 - `zone` – 按广告位
 - `country` – 按用户的国家

默认是按国家 `country`. 如果不想用任何分隔方式, 可以写成 `splitBy=none`. 开发者可以通过多种条件来分隔数据.

> 注意: 同时使用多个域来分隔数据可能会造成数据输出量膨胀, 从而造成网络请求失败, 任何超过60秒的请求都会在60秒时被终止.

- `<scale>` – 包含数据的时间粒度. 时间总是从UTC 00:00开始计的. 提供的时间粒度包括:
 - `all` – 不通过时间进行分隔, 只提供一个指定时间段内的总和. 
 - `hour` –
 - `day` –
 - `week` –
 - `month` –
 - `quarter` –
 - `year` –

默认是 `day`.

- `<startDate>` & `<endDate>` – 包含开始和结束时间. 数据接受以下格式:
 - 负数代表当前日期之前的日子, 比如 `-7` 代表一周前.
 - 日期使用 ISO 格式 `YYYY-MM-DDTHH:mm:SS:hhhZ`, 例如: `2013-02-01T14:00:00.000Z`
如果想要拿到过去一周的数据, 开始日期是 `-7` 结束日期是 `0`.

> 注意: 开始和结束之间会被进位到下一个小时. 例如, `14:00:05.000Z` 会进成 `15:00:00.000Z`. 使用 `day`的时候, 使用非午夜0点的 `<startDate>` & `<endDate>` 仍然可能选择按小时而不是按天.

`<sourceIds>` – 使用逗号分隔开的用来过滤结果的gameid列表. 默认情况下开发者所有的游戏都会统计出来.

例如:
> 注意: 可以使用`sourceIds`来指定自己的部分游戏, 或者不加这个参数来默认拿到自己所有的统计数据.

```
curl -L "http://gameads-admin.applifier.com/stats/monetization-api?apikey=c4ca4238a0b923820dcc509a6f75849bc81e728d9d4c2f636f067f89cc14862c&splitBy=zone,country&fields=adrequests,available,offers,views&start=2013-02-01T00:00:00.000Z&end=2013-03-01T00:00:00.000Z&scale=day&sourceIds=7162"
```

---

