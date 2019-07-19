# COPPA设置及其影响

### 重要提示：项目开启COPPA设置后会导致广告填充率降低。

[COPPA(Children's Online Privacy Protection)](http://www.coppa.org/)是美国政府推出的儿童隐私保护条例。如果您的游戏或应用是针对美国地区13岁以下儿童的，您需要在Unity项目中开启COPPA设置，这样Unity Ads SDK就不会收集您的游戏或应用的所有用户信息（包括GAID/IDFA等）。这也意味着广告填充会有所降低，从而导致广告收益减少。

如果您的游戏或应用不会发布至美国地区的应用商店，请不要开启COPPA。
如果您的游戏或应用会发布至美国地区，但并不是针对13岁以下的儿童，请不要开启COPPA。

如果关于COPPA有任何疑问，欢迎随时联系[unityads-support@unity3d.com](mailto:unityads-support@unity3d.com).