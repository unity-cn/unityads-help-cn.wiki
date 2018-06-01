# 变现盈利与提款流程

## 变现盈利

Unity Ads通过在您的游戏中展示付费广告来产生收益。游戏流量与广告展示数量越多，产生的收益就越高。

Unity Ads针对不同类型的广告设有多种支付节点（例如：完整观看、点击或安装等），并且自动筛选能让您产生最高收益的广告向玩家展示。

### 平均eCPM

Unity Ads的平均eCPM取决于诸多因素，例如：平台、地区、玩家数量以及游戏广告位设置等。其中影响最大的就是游戏的活跃用户数。我们提供了[视频广告最佳设计指南](../faq/Unity视频广告设计指南)来帮助您实现最大化盈利的广告设计。

### 分析盈利数据

您可以访问[Unity Ads开发者变现后台](https://operate.dashboard.unity3d.com/)查看广告变现数据。如果收益数据显示为0，请耐心等待一段时间。系统通常需要5000次展示才能看到比较稳定的收入数据，这是因为服务器需要一些时间来评估您的玩家质量与广告展示数据，以便于进行变现优化。广告展示数据通常是即时统计的，但收入数据会稍后分批计算。所以新账号中平均eCPM较低是正常的，因为此时服务器仅统计了您的广告展示数据，还未开始进行变现优化。5000次展示之后的收入数据更有助于您分析游戏变现潜能。

## 提款流程

Unity Ads现在支持自动提款。在启用自动提款的过渡期，您仍可通过提交发票至财务邮箱来申请提款。更多信息见下方说明。

### 自动付款

符合条件的开发者可以在每月自动提取Unity Ads产生的收益。本文档将介绍在后台为组织配置自动付款的详细步骤。首先，请登陆[Unity ID](https://id.unity.com)系统。

**请注意**：Unity Ads目前仅支持以美元支付。

#### 提现信息

您需要先创建提现信息以便提取Unity Ads收益。提现信息与组织相关联，每个组织中的每项服务对应一份提现信息，所以您只能为Unity Ads设置一个提现账户。

**请注意**：只有组织的所有者（Owner）才能查看、创建或更新提现信息。想了解更多关于组织与角色的信息，请查看文档[**Managing your Organization**](https://docs.unity3d.com/2018.1/Documentation/Manual/OrgsManagingyourOrganization.html) 中的**Members and Groups**部分。

请按照以下步骤查阅目标组织的付款信息：

1. 登录[Unity ID](https://id.unity.com)。
2. 从左侧导航栏中选择 **组织**
3. 从组织列表中选择想要查看的组织（您可在此列表中同时看到您在各个组织中的角色，并确认您是否为组织的**所有者**）。<br><br> **重要**：请确保您当前查看的组织名称正确，尤其是当您同为多个组织的所有者时。否则可能导致款项无法正确查收。<br><br>
4. 从左侧导航栏的子菜单项中选择**提现信息**。

#### 创建提现信息

在组织的**提现信息**页面中，点击**添加收款信息**按钮来创建提现信息。

![Adding a payout profile on the Unity ID dashboard.](https://github.com/unity-cn/unityads-help-cn/wiki/images/PayoutProfile.png)
<p align="center"><i>在Unity ID控制台添加提现信息</i></p>

##### 短信双重验证（TFA）

您必须先为组织开启基于短信的[双重验证](https://zh.wikipedia.org/wiki/%E9%9B%99%E9%87%8D%E8%AA%8D%E8%AD%89)之后才能编辑提现信息。如果该组织未开启双重验证，控制台会提示您先开启。如果已开启，请跳至[填写提现信息](#populating-profile-information)继续阅读。

![Setting up SMS TFA on the Unity ID dashboard.](https://github.com/unity-cn/unityads-help-cn/wiki/images/TFA.png)
<p align="center"><i>在Unity ID控制台中设置短信双重验证</i></p>

1. 点击 **启用双重验证** > **开始启用** 
2. 确认您的Unity Developer Network（UDN）密码，然后点击 **下一步**
3. 输入能够正常接收短信的电话号码，然后点击 **下一步**。
4. 指定的电话号码会收到一个6位数的验证码，在60秒内输入该验证码来启用TFA。

完成以上设置步骤后，返回控制台的提现信息页面 (**组织** > 选择组织名称 > **提现信息**)，然后点击  **+ 添加收款信息** ，完成TFA验证后继续。

##### 填写提现信息
在 **创建提现信息** 页面中，输入下列信息：
* **国家** 和 **地区**
* **收款人**（选择**公司**或**个人**，注意此处一旦设置将无法更改！）
* **公司名称**（仅收款人为公司时填写）
* **EU VAT** (仅收款人为公司时填写，[欧盟增值税ID](https://en.wikipedia.org/wiki/European_Union_value_added_tax); 该条目为选填，但在EU VAT注册的公司应在此处填写提供的ID)
**注意**：芬兰开发者必须作为EU VAT公司注册，且必须预先注册([ennakkoperintärekisteri](https://fi.wikipedia.org/wiki/Ennakkoperintärekisteri))来获取收益。
* **联系人**（仅收款人为公司时填写）及其**邮箱**
* **地址**
* **邮编**
* **城市**

点击**创建**按钮创建提现信息。

![Populating payout profile information on the Unity ID dashboard.](https://github.com/unity-cn/unityads-help-cn/wiki/images/PayoutProfileInfo.png)
<p align="center"><i>在Unity ID控制台填写提现信息</i></p>

现在您的提现信息已填写完毕并保存。之后您随时可以点击 **编辑** （铅笔图标）按钮进行修改。

##### 添加付款方式

Unity支持Paypal及银行转账的方式进行付款（注意，美国地区仅支持境内转账）。可以在**付款方式**页面下的**付款信息**页面中点击**编辑**或**+ 添加付款方式**按钮来编辑或创建付款方式。

![Adding a new payout method on the Unity ID dashboard.](https://github.com/unity-cn/unityads-help-cn/wiki/images/PayoutMethod.png)
<p align="center"><i>在Unity ID控制台添加付款方式</i></p>

在 **添加付款方式** 页面中，从 **付款方式** 下拉列表中选择要使用的付款方式。

![Selecting a payment method for automated payouts.](https://github.com/unity-cn/unityads-help-cn/wiki/images/SelectPayoutMethod.png)
<p align="center"><i>选择自动付款方式</i></p>

* 选择**暂不提现**可保留待支付费用以供后续操作。如果将付款方式改为其它两种，如果账户余额达到[最低取现标准](#minimum-payout-amount-and-fulfillment)，则Unity会自动支付所有余款。
* 选择**银行转账**设置将收益直接转入指定的银行账户（请查阅下方的**银行转账**）。
* 选择**Paypal**则直接使用Paypal账户接收款项（请查阅下方的**Paypal**）

##### 银行转账

您需要提供用来接收款项的银行账户信息。从下拉列表中选择**银行转账**，然后点击**添加银行信息**按钮。

此时您将离开Unity ID控制台并跳转至第三方[Worldpay](https://www.worldpay.com/)继续处理银行信息。

![Rerouting to Worldpay secure payment processing.](https://github.com/unity-cn/unityads-help-cn/wiki/images/Worldpay.png)
<p align="center"><i>跳转至Worldpay加密处理银行信息</i></p>

您当地银行所在国家决定了汇款类型（国内或国际），以及Worldpay请求的信息类型。

![Example banking information form for international transfers.](https://github.com/unity-cn/unityads-help-cn/wiki/images/WorldpayInfo.png)
<p align="center"><i>国际汇款银行信息示例</i></p>

填写完Worldpay表单之后，您会回到之前的 **添加付款方式** 页面。

**注意**： 取决于您当地银行，在处理转账时可能会产生手续费。

##### PayPal

如需设置收款方式为PayPal，您只需要设置最小提现额度（见下方）以及您的Paypal注册邮箱地址。

##### 最小提现额度及条件

可以设置提取款项的最小额度。Unity会以账期60天来每月处理汇款，这表示您所获得的收益会在60天内全额付清，只要您账户中的余额满足您所设置的最小提现额度。

例如，如果您设置的最小提现额度为100美元，您在三月所获得的收益为200美元，您在此前获得的所有收益（200美元）将于五月底付清。

在相同的额度设置下，如果您在三月获得了50美元，然后四月又挣了50美元，那么累计的费用刚好满足最低派息额度，这些费用将在六月底支付。

##### 保存设置

设置好支付方式及最小提现额度后，点击**创建**按钮保存。

#### 激活税务信息

应税务机构要求，Unity需要收集相关的税收信息以便在必要时缴税。如需激活您的税务信息，在 **付款方式** 页面中找到 **Payout Tax Info**，然后点击 **Create** 按钮。

![Adding your tax information on the Unity ID dashboard.](https://github.com/unity-cn/unityads-help-cn/wiki/images/TaxInfo.png)
<p align="center"><i>在Unity ID控制台添加税务信息</i></p>

您将临时离开Unity ID控制台页面，请提供以下信息来完成税务信息验证：

* 您的基本信息
* 接收信息报告文档的许可
* 您的总缴税状况
* 您的电子签名以及使用许可

完成验证后，点击 **Exit interview** 回到 **付款方式** 页面。**Payout Tax info** 一节需要数分钟的时间来更新。更新完毕后，**Tax status** 的内容将变更为 **Validated**

#### 修改提现、付款及税务信息

您可以随时在**提现信息**页面中更改相关信息：

* 在 **提现信息** 中，点击 **编辑** 按钮（注意，您无法编辑发票类型）。
* 在 **付款方式** 中，点击 **编辑** 按钮。
* 在 **Payout Tax** 中，点击 **Update** 按钮。

**请注意**： 任何改变均不会影响当月的自动付款。如果您希望此更改立刻生效，请联系Unity Ads支持。

#### 提现记录

您可以按以下步骤随时查看Unity Ads付款记录：

1. 登陆 [Unity ID](https://id.unity.com)。
2. 在左侧导航栏中选择 **组织**。
3. 从列表中选择希望编辑的组织。
4. 在左侧导航栏子菜单中选择 **交易记录**。
5. 选择 **提现** 标签
6. 指定需要查询日期区间，点击 **查找** 按钮即可看到发票列表。

如果您在使用时遇到任何自动付款相关的问题，请联系[Unity Ads支持](mailto:unityads-support@unity3d.com)。

### 发票信息

在申请提款时，您需要将发票发送至*accountspayable-fi@unity3d.com*，提款金额不得少于100美元。提款步骤如下：

1. 下载[发票模板](https://oc.unity3d.com/index.php/s/mqSLP3A33jVlDsi/download)并按要求填写。如果首次申请提款，需同时发送您的[银行信息表](https://secure.applifier.com/unityads/files/WireTransferForm-UnityAds.pdf)。您可以参考[带中文信息的银行信息表](https://oc.unity3d.com/index.php/s/jhlYb5k4WckPGbX)进行填写。
2. 将填好的文件转为PDF格式发送至*accountspayable-fi@unity3d.com*申请提款。

为保证提款顺利，您的发票中必需包含正确的银行信息，尤其是[SWIFT code](https://en.wikipedia.org/wiki/ISO_9362)。发票类目请按照您当地的法律规定自行填写。

想了解更多相关信息，请您查阅[Unity Ads付款说明文档](https://secure.applifier.com/unityads/files/PaymentRequest-UnityAds.pdf)。

#### 开发者ID

您可以在[Unity Ads后台](https://operate.dashboard.unity3d.com/)查看开发者ID，点击左侧导航菜单中的Invoices即可。

![DeveloperID](https://github.com/unity-cn/unityads-help-cn/wiki/images/DeveloperID.png)

#### 发票号

可以选择便于您记录的数字来作为您申请提款的发票号。例如，首次申请提款可使用“0000001”。如果代表公司申请提款，请咨询贵公司的财务来填写发票号。

### 付款时长

从Unity收到您的发票开始，需要30天的时间来处理并付款。当您观察到账号中余额减少，就表示我们已经开始处理您的提款申请。我们会在第30天将这笔汇款提交至银行，通常还需要3～5个工作日才会抵达您的银行账户。为了您的账户信息安全，请确保将银行信息发送至*accountspayable-fi@unity3d.com*邮箱，Unity不会从任何其它途径要求您提供银行信息。

### 付款方式

目前Unity Ads仅支持以电汇方式向开发者付款。首次申请提款时须向我们发送您的[银行信息表](https://secure.applifier.com/unityads/files/WireTransferForm-UnityAds.pdf)。如果您所在的地区不支持电汇，请发送邮件至*accountspayable-fi@unity3d.com*，我们的财务会帮助您解决。

### 个税

#### 个人申请提款

您可以个人名义申请提款，而非代表公司。以个人名义提款时，您需要在发票的公司名称处填写您有效证件上的姓名。同时请确保该姓名与您组织中所有人（Owner）的姓名一致。

通常以个人名义申请付款，须遵守您当地政府与芬兰之间的税收协议。该协议可避免双重扣税并指导个税缴纳相关规定。广告收入税率通常为0～15%，但某些国家可能更高。请您联系当地税务机构了解详情。

Unity不会为自动为您扣税，您需要自行缴纳必要的税款。

#### 增值税号（VAT number）

仅欧盟成员国的开发者须填写[增值税号](https://en.wikipedia.org/wiki/VAT_identification_number)，可根据当地法律查询如何申请增值税号。如果没有增值税号，则在相应字段中填写“No VAT”或“None”即可。