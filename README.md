# About Me: Pomelo

嗨，我是柚子（Pomelo）。

我喜欢做让复杂信息更容易看懂的产品。最近在做记忆宫殿，想让 AI 陪人一起读书、看剧、记笔记。

## [记忆宫殿 · Memory Palace](https://dsh-palace.pages.dev)

**一个懂你在想什么的 AI。**

[![记忆宫殿 · 写下一句话，AI 帮你整理成一格](https://raw.githubusercontent.com/feolhn/dsh-palace/main/assets/readme/remember.zh.jpg)](https://dsh-palace.pages.dev)

读书时碰到一句没看懂的话，我经常要切到另一个应用，告诉 AI 我在读哪本书、刚读到哪里。等聊完回来，还得找刚才读到的那一行。

我想让 AI 陪我一起读。于是我和设计师朋友做了记忆宫殿，一款把个人 AI 和笔记结合起来的 DeepSeek Harness 插件。书、课、剧和随手的念头都能放进一格。你只管记、只管聊，AI 帮你整理，也慢慢记住你。

这是目前我投入最多的个人开源项目。我第一次和设计师一起维护一个仓库，逐个审阅 PR，按里程碑安排迭代，再把新版本发布到 npm。

[在线逛一逛 ↗](https://dsh-palace.pages.dev) · [GitHub](https://github.com/feolhn/dsh-palace) · [npm](https://www.npmjs.com/package/dsh-palace)

## [模志 · Moderu](https://moderu.net)

**一个给大模型打分、写短评、发表情包的社区。**

https://github.com/user-attachments/assets/92fff865-fe20-4d07-bc99-9697c6c22c52

跑分榜单已经够多了。我更想知道，一个模型搭配我每天用的工具，写起代码来到底顺不顺手？

在模志，你可以像在豆瓣标记电影一样，标记自己用过的模型和工具组合，给它们打分、写评价。要是觉得一个模型的脾气很难用文字形容，也可以上传一张它的表情包。

这是我第一次做完整的社区，也是第一次尝试从一个小圈子开始冷启动。

[体验模志 ↗](https://moderu.net) · [GitHub（私有）](https://github.com/feolhn/moderu)

## [布丁找房 · Pudding](https://apartment.feolhn.cn/)

**一张上海品牌长租公寓和服务式公寓的地图。**

身边不少朋友在上海找房，最想要的是能安稳地住上几年。他们想知道，通勤范围内有哪些长期经营的品牌公寓？谁在运营？大概多少钱？

偏偏越是抢手的公寓，越少需要打广告。有的门店只在微信小程序里留了一点信息，连地址都得翻好几处才能确认。我一家家找，再和 AI 一起整理、核对，把分散的门店、品牌、价格和联系方式放到同一张地图上。

布丁还在打磨中。我希望把它做成一个完全开源的公益项目，让住在附近的人也能顺手补上一家新店，或改正一个过期的电话号码。

[打开地图 ↗](https://apartment.feolhn.cn/) · [GitHub（私有）](https://github.com/feolhn/pudding-home)

## [拾流 · Streamlet](https://github.com/feolhn/streamlet)

**直播还在继续，已经讲过的重点可以先读起来。**

拾流是我为 Frontier 做的实时内容处理实验。同一场业绩会直播，可以有几种读法。中途加入的人可以先看摘要，关心某个问题的人可以读问答亮点，想核对原话时还能回到转写稿。

我主要在尝试怎样让这些内容跟着直播进度持续更新，以及怎样把文字、图表和演示材料放在一起读。

[工作流与提示词 · GitHub（私有）](https://github.com/feolhn/streamlet)

## [IPO Daily](https://ipo.feolhn.cn/)

北交所打新最火的那阵子，我每次都得翻好几个页面，才能弄清楚哪天申购、要准备多少钱。

于是我给自己做了个看板，把分散的新股数据整理到一张日历里，方便一起看申购日程和资金需求，也能查到沪深新股的申购信息。

[打开看板 ↗](https://ipo.feolhn.cn/) · [GitHub（私有）](https://github.com/feolhn/ipo-daily)

## [瞬见 · Glimpse](https://info-to-image.feolhn.cn/)

**万千内容，一图瞬见。**

把文章、研报或零散的想法发给瞬见，它会把内容整理成一张信息图。

我花了很多时间调整提示词，试着让模型少放几个装饰性的图标，删掉没人会读的小字，把最重要的内容放在第一眼就能看到的地方。

<p align="center">
  <a href="https://raw.githubusercontent.com/feolhn/feolhn/main/assets/glimpse/cl-bench-life.png"><img src="assets/glimpse/preview.webp" width="360" alt="瞬见生成的 CL-bench Life 信息图，对比专业场景与真实生活中的上下文学习任务"></a>
</p>

*瞬见生成示例 · CL-bench Life · [查看原图](https://raw.githubusercontent.com/feolhn/feolhn/main/assets/glimpse/cl-bench-life.png)*

图中 14.5% 的虚线位置与横轴刻度不符，研究数据请以原文为准。

[体验瞬见 ↗](https://info-to-image.feolhn.cn/) · [GitHub（私有）](https://github.com/feolhn/glimpse)

## Frontier

我曾参与开发 Frontier，一款面向金融用户和各类前沿科技爱好者的社区产品，目前仍在开发中。

我全程参与了投研评测集 DeskBench 的出题讨论，学会了设计评测（eval）和评分标准（rubric）。我发现，同一个模型换个运行框架（Harness），表现就可能相差很大。长远来看，我更看好能考察研究判断力的开放题。

在 Frontier，我也研究过如何清洗、筛选和重新组织不同即时通讯（IM）平台的群聊消息，让人不用翻完整段聊天就能找到重要信息。

## [PomeFi](https://github.com/feolhn/PomeFiDemo#readme)

**一页能讲清一家上市公司吗？**

这是我做的第一款产品。我把公司资料、财务摘要、关键事件、未来日历和公司关系放进五张卡片，做了一个单页的 A 股个股百科。

PomeFi 来自 Pomelo 和 Finance。做第一个产品的时候，我就想给它起个和自己昵称有关的名字，顺便让金融应用可爱一点。

[项目介绍 ↗](https://github.com/feolhn/PomeFiDemo#readme) · [GitHub](https://github.com/feolhn/PomeFiDemo)

## 其他

- [达选 · Dario Daily](https://dario-daily.pages.dev/) · 发现大家都爱转发 Dario 的讲话，索性花了一个小时给他做了个语录网站。可以评论、发表情包，还能一键生成分享卡片。[GitHub ↗](https://github.com/feolhn/dario-daily)
- [自媒体工作台](https://github.com/feolhn/dsh-media-desk) · 我从「蜗牛的科技笔记」的[原项目](https://github.com/woniuniuniu/dsh-media-desk) fork 了一份，为模志做了几处小调整，支持切换封面配色、逐页调整字号和复用个人提示词。
