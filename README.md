# 2026 机场订阅怎么导入？Clash Verge Rev、小火箭、v2rayN、安卓客户端图文步骤与常见报错（持续更新）

> **最后核实：2026 年 12 月 13 日**
> 买了机场，拿到一串订阅链接，下一步卡住的人比想象中多：客户端那么多不知道装哪个，导进去节点全是超时，开了以后国内网站反而变慢。这份手册按平台一步步来，最后把最常见的几个报错一起讲了。
> 网页版：**https://52fanqiang.github.io/dingyue-guide/**

> 📌 **推广 · 我在用的机场：[甲壳虫](https://jkcvpn.com/app/register?code=F8MVASK3)**
>
> 一条订阅链接，Clash、小火箭、v2rayN、sing-box 都能直接导入，用户中心里有 Clash Verge Rev、v2rayN、FlClash、Hiddify 等客户端的分步教程。用邀请码 <strong>F8MVASK3</strong> 注册打 8 折，注册送 1GB 试用；官网写明用了后量子加密，只卖月付，10 元起，支付宝、微信能付。
>
> 缺点也写在这：只有五个地区，买了不退款，试用只有 1GB。为什么选它，见下文[我用的订阅](#我用的订阅)。

**目录**
- [先说结论](#先说结论)
- [订阅链接是什么](#订阅链接是什么)
- [Windows：Clash Verge Rev 和 v2rayN](#windowsclash-verge-rev-和-v2rayn)
- [Mac：Clash Verge Rev 或 FlClash](#macclash-verge-rev-或-flclash)
- [iPhone：小火箭（Shadowrocket）](#iphone小火箭shadowrocket)
- [安卓：Clash Meta for Android、FlClash、Hiddify](#安卓clash-meta-for-androidflclashhiddify)
- [规则、全局、直连：模式怎么选](#规则全局直连模式怎么选)
- [常见问题：导入失败、节点全部超时、国内网站变慢](#常见问题导入失败节点全部超时国内网站变慢)
- [我用的订阅](#我用的订阅)
- [常见问题 FAQ](#常见问题-faq)
- [更新记录](#更新记录)

---

## 先说结论

- <strong>订阅链接等于账号密码</strong>，别发到群里、别发给别人，泄露了去机场用户中心重置。
- <strong>新手的选择</strong>：电脑用 Clash Verge Rev，iPhone 用小火箭（Shadowrocket），安卓用 Clash Meta for Android 或 FlClash。
- <strong>客户端只从项目的官方 GitHub 发布页下载</strong>，搜索结果里的「中文版」「汉化版」「破解版」都别碰。
- <strong>日常用规则模式</strong>，国内网站直连、国外走代理；全局模式只在排查问题时临时开。

## 订阅链接是什么

买了机场以后，用户中心里会给你一串链接，这就是订阅链接。客户端拿着它去机场的服务器上取一份节点列表，以后机场加了节点、换了地址，客户端点一下「更新订阅」就能拿到新的。

有两点要知道：

- <strong>不同客户端可能要不同格式的链接</strong>：很多机场会分别给 Clash 用的、小火箭和 v2rayN 用的链接，导入前看清楚复制的是哪一个；
- <strong>谁拿到链接谁就能用你的流量</strong>，所以它跟密码一样要保管好。截图发给别人帮你看问题之前，先把链接打码。

## Windows：Clash Verge Rev 和 v2rayN

<strong>Clash Verge Rev</strong>（新手推荐）：

1. 到项目的 GitHub 发布页下载 Windows 安装包，装好打开；
2. 左边点「订阅」，把订阅链接粘贴到上面的输入框，点「导入」；
3. 导入成功后，在订阅卡片上点一下，让它成为当前使用的配置；
4. 左边点「代理」，选一个节点，平时选不带倍率的就行；
5. 回到「设置」或首页，打开「系统代理」。浏览器能上外网，就成功了。

命令行、部分游戏和软件不认系统代理，需要的话在设置里打开「虚拟网卡模式」（也叫 TUN 模式），第一次打开会要求管理员权限或安装服务。

<strong>v2rayN</strong>：同样从项目的 GitHub 发布页下载，打开后在菜单「订阅分组」里找到「订阅分组设置」，添加一条，把链接填进地址栏保存，再点「更新订阅」，节点就会出现在列表里。选中节点后，把底部的系统代理设成自动配置。

*下载地址：[Clash Verge Rev 发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases) · [v2rayN 发布页](https://github.com/2dust/v2rayN/releases)*

## Mac：Clash Verge Rev 或 FlClash

Mac 上同样推荐 Clash Verge Rev，导入步骤和 Windows 一样；也可以用 FlClash，界面更简单。

Mac 最常见的问题是打开时提示「已损坏，无法打开」或「无法验证开发者」，这是因为这类开源软件没有经过苹果公证，不代表真的坏了：

- 先试：打开「系统设置 → 隐私与安全性」，往下翻能看到刚才被拦的软件，点「仍要打开」；
- 还不行：打开「终端」，输入 `xattr -cr ` 加一个空格，再把「应用程序」文件夹里的这个软件拖进终端窗口，回车，然后重新打开。

前提是安装包确实是从官方 GitHub 发布页下的，来路不明的包别这么操作。

*下载地址：[FlClash 发布页](https://github.com/chen08209/FlClash/releases)*

## iPhone：小火箭（Shadowrocket）

小火箭在国区 App Store 搜不到，要用外区 Apple ID 登录 App Store 购买，是付费软件。<strong>别用网上的「共享 Apple ID」</strong>，有被锁机勒索的风险。外区账号怎么弄，可以参考这份 [iPhone 手册](https://chinesevpn.github.io/iphone-vpn-china/#appleid)。

1. 在机场用户中心复制订阅链接（选小火箭用的那个）；
2. 打开小火箭，它一般会自动识别剪贴板里的链接，提示是否添加，点添加即可；
3. 没有自动弹出的话，点右上角的「+」，类型选「Subscribe」，把链接粘贴到网址一栏，点「完成」；
4. 回到首页，在节点列表里选一个节点，打开最上面的开关，第一次会提示添加 VPN 配置，选允许；
5. 首页的「全局路由」选「配置」，就是按规则分流，国内网站直连。

## 安卓：Clash Meta for Android、FlClash、Hiddify

安卓的客户端选择最多，新手从下面任意一个开始：

- <strong>Clash Meta for Android</strong>：打开后进「配置」，点「新配置」，选「URL」，把订阅链接粘贴进去保存，回到配置列表选中它，再回首页点启动；
- <strong>FlClash</strong>：界面更新、更简洁，在「配置」里添加订阅链接，导入后在首页开启；
- <strong>Hiddify</strong>：支持的订阅格式多，添加订阅后一键连接，适合不想研究配置的人。

第一次连接会弹出「连接请求」，问是否允许建立 VPN，点确定。国产手机记得给客户端打开自启动、把省电策略设成不限制，不然锁屏一会儿就断。安装包只从项目的 GitHub 发布页下。

*下载地址：[Clash Meta for Android 发布页](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) · [FlClash 发布页](https://github.com/chen08209/FlClash/releases) · [Hiddify 发布页](https://github.com/hiddify/hiddify-app/releases)*

## 规则、全局、直连：模式怎么选

| 模式 | 意思 | 什么时候用 |
|---|---|---|
| 规则（Rule，小火箭里叫「配置」） | 按规则分流：国内网站直连，国外网站走代理 | 日常一直用这个 |
| 全局（Global） | 所有流量都走代理，国内网站也绕出去 | 某个国外网站打不开，临时切过来排查 |
| 直连（Direct） | 所有流量都不走代理 | 临时不想用代理时 |

## 常见问题：导入失败、节点全部超时、国内网站变慢

<strong>导入失败</strong>，按顺序查：

- 链接有没有复制完整，前后有没有多出空格；
- 复制的是不是这个客户端对应格式的链接，Clash 系的客户端要用 Clash 格式；
- 订阅地址本身是不是被墙了：有的机场订阅域名在国内打不开，客户端更新订阅会失败。可以在机场用户中心找备用订阅地址，或者在客户端里选「通过代理更新订阅」。

<strong>导入成功，但节点全部超时</strong>：

- 先去用户中心看一眼：套餐是不是到期了，流量是不是用完了；
- 看系统时间是不是准的，时间差太多会导致所有节点都连不上；
- 延迟测试显示超时，不一定真不能用，选一个节点打开网页试试；
- 在学校、公司的网络上连不上，换手机流量试；同一节点有「备用」连接方式的，换备用试。

<strong>开了以后国内网站变慢</strong>：多半是开成了全局模式，切回规则模式。

<strong>订阅链接不小心发出去了</strong>：马上去机场用户中心重置订阅链接，大多数机场都有这个按钮，重置后旧链接失效，再把新链接重新导入一次。

## 我用的订阅

我现在用的是[甲壳虫](https://jkcvpn.com/app/register?code=F8MVASK3)的订阅，邀请码 <strong>F8MVASK3</strong>，注册打 8 折。从导入这件事上说，它省心的地方是：不用装它家的 App，Clash、小火箭、v2rayN、sing-box 都能直接导入；用户中心里有 Clash Verge Rev、v2rayN、FlClash、Clash Party、Hiddify、Clash Mi 这些客户端的分步教程，Mac 提示「已损坏」怎么办也写了；节点名字里倍率、备用、住宅 IP 标得很清楚，不用猜。

其他方面：只卖月付，10 元起；香港、美国、日本、新加坡、德国五个地区；官网写明用了后量子加密；支付宝、微信付款，注册送 1GB 试用。缺点照写：地区只有五个，买了不退款，试用只有 1GB。

## 常见问题 FAQ

**Q：机场订阅链接导入失败怎么办？**
A：先检查链接是否复制完整、前后有没有空格；再确认复制的是这个客户端对应格式的链接；如果订阅地址在国内打不开，到机场用户中心找备用订阅地址，或在客户端里选择通过代理更新订阅。

**Q：导入订阅后所有节点都超时是怎么回事？**
A：先看用户中心里套餐是否到期、流量是否用完；再检查电脑或手机的系统时间是否准确；延迟测试超时不一定不能用，选一个节点实际打开网页试试；学校、公司网络连不上的，换手机流量或换备用连接方式。

**Q：Windows 用 Clash Verge Rev 还是 v2rayN？**
A：两个都行。新手推荐 Clash Verge Rev，界面直观，规则分流开箱即用；v2rayN 支持的协议和内核更多，适合愿意多折腾一点的人。两者都要从项目的官方 GitHub 发布页下载。

**Q：Mac 打开 Clash 提示「已损坏」怎么办？**
A：这是开源软件没经过苹果公证导致的。先到「系统设置 → 隐私与安全性」里点「仍要打开」；不行的话，在终端里输入 xattr -cr 加空格，再把应用拖进终端回车。前提是安装包来自官方 GitHub 发布页。

**Q：订阅链接泄露了怎么办？**
A：马上到机场用户中心重置订阅链接，大多数机场都提供这个功能，重置后旧链接失效，再把新链接重新导入客户端。以后截图求助前先把链接打码。

## 更新记录

- **2026-12-13**：首次发布（订阅链接是什么，Windows、Mac、iPhone、安卓的客户端和导入步骤，模式怎么选，常见报错，FAQ）。

---

> 客户端更新快，菜单名字和位置会变，本手册会跟着改。觉得有用请 Star ⭐。
> 相关手册：[机场怎么选](https://52fanqiang.github.io/jichang-guide/) · [机场跑路记录](https://52fanqiang.github.io/jichang-paolu/)
> *文中含推广链接，导入方法对任何一家机场的订阅都适用。*
