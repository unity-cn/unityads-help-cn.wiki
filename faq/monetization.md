/*  
Title: Monetization FAQs  
Sort: 2  
*/

#### 集成 FAQ

* [我应该使用哪个版本的Unity呢?](#which-version-of-unity-should-i-be-using-)
* [Which platforms are supported by Unity Ads?](general#which-platforms-are-supported-with-unity-ads-)
* [为什么我的游戏里看不到广告呢?](#why-am-i-not-able-to-see-any-ads-in-game-)
* [为什么我只能看到2, 3个广告呢?](#why-am-i-only-seeing-2-or-3-ads-at-a-time-)
* [正在使用 Unity Ads 的游戏例子?](#what-are-some-games-that-currently-use-unity-ads-)
* [能否从我的游戏中阻止某种特定类型游戏的广告?](#is-it-possible-to-block-certain-types-of-ads-from-my-game-)
* [能否阻止特定开发者?](#is-it-possible-to-block-ads-from-certain-developers-)

#### 数据 FAQ

* [有没有可能有 impression, _ad requests_ 却是0?](#is-it-possible-to-have-impressions-but-have-0-_ad-requests_-)
* [是否可能让它自动生成统计报告?](#is-it-possible-to-automatically-generate-stat-reports-)
* [统计数据多久更新一次呢?](#how-often-are-monetization-stats-updated-)

#### 收入 FAQ

* [为什么我都有了100 impression 了却还是没有任何收入呢?](#why-am-i-not-seeing-any-revenue-even-with-100-impressions-)
* [收入是根据广告完整观看的量, 还是游戏安装的量?](#is-revenue-earned-by-completed-views-or-based-on-installs-)
* [我的游戏能赚多少钱?](#how-much-money-can-i-expect-to-make-with-my-game-)

#### 付款(Unity向开发者) FAQ

* [付款流程是什么样的?](#how-does-the-payment-process-work-)
* [可以付到我的贝宝(PayPal)或者支付宝账户吗?](#can-you-send-payments-to-my-paypal-account-)
* [发票上哪些信息是必须的?](#what-information-is-required-in-the-invoice-)
* [我是个人, 不是公司的话, 也能收到支付吗?](#can-i-be-paid-as-an-individual-instead-of-as-a-comnpany-)
* [作为个人, 我需要付税费吗?](#do-i-need-to-pay-taxes-on-payments-as-an-individual-)
* [我需要提供VAT号码吗?](#do-i-need-to-provide-a-vat-number-)
* [我多久才能收到付款?](#when-can-i-expect-to-be-paid-)
* [我的收入已经被减掉了, 但我还是没收到给我的打款呀. 可能是什么原因呢?](#my-earnings-balance-was-deducted-by-the-amount-invoiced-but-i-have-yet-to-receive-payment-what-is-the-reason-for-this-)

----

#### 我应该使用哪个版本的Unity呢?

建议使用最新的稳定版.

如果您使用 Unity 5.2 或者之后的版本, 建议使用引擎内 [Services window in Unity][3].

如果使用 Unity 4.3 及以上版本, 那么可以使用Unity资源包 [Unity Ads asset package][4] 的形式

不管以哪种形式, 都建议使用最新的 Unity Ads.

> _**注意:** 在使用Unity Ads在自己的应用/游戏内展示广告的时候, Unity并不是必须的. 用户可以使用别的引擎或者平台原生的开发方式, 并使用平台SDK的方式集成Unity Ads._

[⇧ Back to top](#integration-faqs)

----

#### 为什么我的游戏里看不到广告呢?

#### 为什么我只能看到2, 3个广告呢?

Please be aware, the availability of ads is not guaranteed. This is why we provide methods to first check if ads are ready, and can be shown.

**Users are limited by default to 25 ads per day (on a rolling 24hr basis) per app. Users are also limited to seeing the same ad only once per hour.**

For most of Europe and North America, this typically is not an issue. In countries where fill may be somewhat limited, the effects of this can be more obvious. For instance, if there are only 12 ad campaigns available in a user's country, they will only be able to see up to 12 ad campaigns per hour.

In any case, if the user exhausts their daily limit of 25 ads, they won't see any more ads until the next day. During development, it's recommended that you enable test mode to ensure you will always have test ads available.

[⇧ Back to top](#integration-faqs)

----

#### 正在使用 Unity Ads 的游戏例子?

There are many games successfully monetizing with Unity Ads. These are just a few good examples:
* _**Crossy Road**_ ([iOS][5], [Android][6]) -- [Made with Unity][7].
* _**Temple Run 2**_ ([iOS][8], [Android][9]) -- [Made with Unity][10].
* _**Sonic Dash**_ ([iOS][11], [Android][12]) -- Made with Unity.
* _**4 Pics 1 Word**_ ([iOS][13], [Android][14]) -- Native SDK integration.
* _**Dumb Ways to Die**_ ([iOS][15], [Android][16] -- Native SDK integration with Adobe AIR.

[⇧ Back to top](#integration-faqs)

----

#### 能否从我的游戏中阻止某种特定类型游戏的广告?

You can select to filter out genres in your Unity Ads dashboard.

Please [contact us][100] if this feature is not available at the moment.

[⇧ Back to top](#integration-faqs)

----

#### 能否阻止特定开发者?

Yes you can. Contact unityads-support@unity3d.com and tell what you want to block and we will block them for you.

[⇧ Back to top](#integration-faqs)

----

#### 有没有可能有 impression, _ad requests_ 却是0?

Yes, and the reason for this is because **ad requests** are a sampled value.

Impressions are counted each time a video is **started**. Only every 23rd **ad request** is recorded due to sampling. If you have only a handful of ad requests per day, only every 13th of them is added to the statistics.

[⇧ Back to top](#stats-faqs)

----

#### 是否可能让它自动生成统计报告?

You can get automated reports from the Publisher admin panel to be sent to your email. Go to Reports => Automated Reports, configure the report and select the frequency and the emails to send it to.

[⇧ Back to top](#stats-faqs)

----

#### 统计数据多久更新一次呢?

Hourly statistics are updated a few minutes after the hour and daily statistics 15 minutes past UTC midnight.

The report you can access on the admin panel is not realtime. Report is updated in hourly, but the revenue information from the ads can take up to seven days to be reported back to our system.

[⇧ Back to top](#stats-faqs)

----

#### 为什么我都有了100 impression 了却还是没有任何收入呢?

一般来说, 5000个或者更多的 impression 才能够衡量出您的用户观看广告的质量如何, 所以5000个 impression 后才看到是后入是很正常的, 请不用担心!

[⇧ Back to top](#revenue-faqs)

----

#### 收入是根据广告完整观看的量, 还是游戏安装的量?

开发者的收入是随着游戏中产生的流量和观看而产生的. 并没有固定的公式来计算是根据展示还是点击或者是安装. 我们的系统会选择对开发者来说最优的广告视频来展示给终端用户.

[⇧ Back to top](#revenue-faqs)

----

#### 我的游戏能赚多少钱?

The revenue for your game depends on many factors - which platform are you on (iOS or Android), from which country your players are from, what kind of placements you do, etc., but most important is the number of players you have.

Typically the revenue delivered per 1000 video starts is between 6 .. 12 USD, depending on the country.

[⇧ Back to top](#revenue-faqs)

----

#### 付款流程是什么样的?

Unity Ads 现在只支持电汇的方式支付给开发者收入. 每次想要请求支付, 开发者需要向[accountspayable-fi@unity3d.com][200]提交一个发票, [模板在这里][17]. 最小的提交金额是 $100 USD.

在第一次提交发票的同时, 还需要包含一份[银行信息表][18].

更详细的信息可以查看 [支付文档(Payment Request Documentation)][19].

[⇧ Back to top](#payment-faqs)

----

#### 可以付到我的贝宝(PayPal)或者支付宝账户吗?

No, unfortunately Unity Ads does not use PayPal for earnings payments at this time. However, we are working to provide additional methods of payment.

[⇧ Back to top](#payment-faqs)

----

#### 发票上哪些信息是必须的?

The basic things we require are listed on Unity Ads payment request instructions (see above). For payment your banking details are needed, including a proper SWIFT code. Our financial system cannot process payments to bank accounts without a SWIFT code. The items you have to present in your invoice depend on your country’s finance laws, so we can’t provide a general template. You can find many templates with search engines.

[⇧ Back to top](#payment-faqs)

----

#### 我是个人, 不是公司的话, 也能收到支付吗?

Yes we can pay you. However we handle private persons a bit differently:

- When asked to enter a company name, simply enter your own name instead.

- As for VAT, EU members are only required to enter a VAT number if they currently have one. If you are a EU member, you don't need to apply for a VAT number to use Unity Ads. If you do not have a VAT number, simply enter "none" in the field when prompted.

For more information about payment requests, please review the following document:
https://secure.applifier.com/unityads/files/UnityAds_payment_request_october.pdf

[⇧ Back to top](#payment-faqs)

----

#### 作为个人, 我需要付税费吗?

In general, there are no taxes to be deducted from payments to companies or similar entities. However, if you are a private person, the payments are governed by tax agreements between your country and Finland.

These agreements are in place to reduce any possible double taxation and sets guidelines for personal taxation rules. In general, the taxes for ad income are usually between 0 and 15%, but can also go higher for certain countries.

You should consult your own tax office for further guidance or ask our support for specific tax percentages.

**We won't deduct any taxes from your payment. Handling taxes for your revenue is on your response.**

[⇧ Back to top](#payment-faqs)

----

#### 我需要提供VAT号码吗?

VAT (Value Added Tax) number is required in European Union. The local legislation in each country specifies when you need to apply for a VAT number.

If you do not have it, just state ”No VAT” to the field. If you have one, please state it to the corresponding field and also to each invoice in EU format.

[⇧ Back to top](#payment-faqs)

----

#### 我多久才能收到付款?

Once you have invoiced your earnings from us, it will take 30 days for us to release the funds (upon the receipt of the invoice). Please add few business days for the wire to come through. Please send the invoices to the email address specified in this document, not to any personal email accounts. The invoices are thus recorded correctly and properly processed in our system.

[⇧ Back to top](#payment-faqs)

----

#### 我的收入已经被减掉了, 但我还是没收到给我的打款呀. 可能是什么原因呢?

When you see the funds deducted from your account, you can be sure the payment has been checked, processed and moved to payment.

It does not mean the funds have been paid, it means they have been cleared. The payment date is net 30 days upon receipt of the invoice. The balance won’t necessarily change immediately after you have sent the invoice to us.

[⇧ Back to top](#payment-faqs)


[1]: http://unity3d.com/get-unity/download/archive
[2]: http://unity3d.com/unity/qa/patch-releases
[3]: http://docs.unity3d.com/Manual/UnityAdsHowTo.html
[4]: https://www.assetstore.unity3d.com/en/#!/content/21027
[5]: https://itunes.apple.com/en/app/crossy-road-endless-arcade/id924373886?mt=8
[6]: https://play.google.com/store/apps/details?id=com.yodo1.crossyroad
[7]: http://madewith.unity.com/games/crossy-road
[8]: https://itunes.apple.com/us/app/temple-run-2/id572395608?mt=8
[9]: https://play.google.com/store/apps/details?id=com.imangi.templerun2
[10]: http://madewith.unity.com/games/temple-run-2
[11]: https://itunes.apple.com/us/app/sonic-dash/id582654048?mt=8
[12]: https://play.google.com/store/apps/details?id=com.sega.sonicdash
[13]: https://itunes.apple.com/us/app/4-pics-1-word/id595558452?mt=8
[14]: https://play.google.com/store/apps/details?id=de.lotum.whatsinthefoto.us
[15]: https://itunes.apple.com/fi/app/dumb-ways-to-die/id639930688?mt=8
[16]: https://play.google.com/store/apps/details?id=air.au.com.metro.DumbWaysToDie
[17]: https://secure.applifier.com/unityads/files/Invoice_example-UnityAds.xlsx
[18]: https://secure.applifier.com/unityads/files/WireTransferForm-UnityAds.pdf
[19]: https://secure.applifier.com/unityads/files/PaymentRequest-UnityAds.pdf
[100]: ../help/contact
[200]: mailto:accountspayable-fi@unity3d.com
