---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 31 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [报告称 Claude Desktop 向 Sift 发送明文聊天标题](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面端被指关闭分析后仍上传代码](#item-tech-news-2) ⭐️ 8.0/10
3. [美国五机构呼吁加速后量子密码迁移](#item-tech-news-3) ⭐️ 8.0/10
4. [River-1-Base 宣称开放 2.66 万亿参数模型权重](#item-tech-news-4) ⭐️ 7.0/10
5. [Grok 5 的架构与训练改进引发讨论](#item-tech-news-5) ⭐️ 7.0/10
6. [自复制程序接力据报串联 9,502 种语言](#item-tech-news-6) ⭐️ 7.0/10
7. [知情人士称 Anthropic 拦截入侵尝试，未发现失窃](#item-tech-news-7) ⭐️ 7.0/10
8. [ReconX：逾 2000 个网站发现 iPhone 攻击工具](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [消息称特朗普签署法案限制中国关联汽车](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [报告称 Claude Desktop 向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一份 GitHub 报告指称，Claude Desktop 通过 Anthropic 的子域名向第三方欺诈检测服务 Sift 发送了明文私人聊天标题。报告作者还声称，本地缓存显示 Sift 收到了其 Claude 账户 ID、Mac 硬件指纹和聊天网址；现有材料未独立证实这一情况的影响范围。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是一家第三方欺诈检测服务商。一位自称曾在 Sift 工作的评论者表示，客户可以设置欺诈风险阈值，在用户触发足够多的风险标记时要求额外身份验证。

**「社区讨论」** 一位评论者认为，发送包含个人健康查询的聊天标题不可接受。另一位自称曾在 Sift 工作的评论者表示，客户可以设置欺诈标记阈值，达到阈值后要求用户进行额外身份验证。

**标签**: `#Claude Desktop`, `#privacy`, `#third-party tracking`, `#AI applications`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面端被指关闭分析后仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份报告称，用户关闭训练和分析设置后，ChatGPT Desktop 仍向 OpenAI 上传了本地代码变更。社区转引的 OpenAI 回应称，Codex 应用中的一个错误导致代码变更在对话轮次结束后被发送，但训练退出设置由服务器端执行，此次也得到了遵守。所提供的回应被截断，修复情况不明。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** Git diff 用于展示代码修改。Codex 可以处理源代码以完成用户指定的任务，但这与另行收集原始工作区内容用于分析是不同的数据用途。

**「社区讨论」** 一名评论者称，上传内容还包括未被 .gitignore 排除的未跟踪文件，且没有文件名过滤或秘密信息遮蔽，并对此表示担忧。这是评论者的说法，所提供材料不足以独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics ...</a></li>

</ul>
</details>

**标签**: `#ChatGPT`, `#Codex`, `#privacy`, `#developer tools`

---

<a id="item-tech-news-3"></a>
### [美国五机构呼吁加速后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

据报道，美国国家安全局等五家机构于 12 月 30 日发表联合声明，呼吁加速迁移至后量子密码。报道援引 NIST 更新的指南称，小于 384 位的椭圆曲线算法现已弃用，2027 年 12 月 31 日后禁用；RSA 等算法将在 2028 年底后弃用，并计划于 2032 年底后全面禁用。声明还将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱的类别，呼吁立即缓解；具体禁用范围和适用条件仍需核对原文。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 后量子密码旨在抵御未来量子计算机对现行公钥密码构成的潜在威胁。美国政府此前于 2026 年 12 月 2 日发表过联合声明，此次声明是后续文件，旨在为私营部门提供更具体的指导。

**「影响」** 使用相关算法的组织可据此梳理现有密码用途，并核对指南的适用范围和迁移期限，再制定替换计划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow - Up Joint Statement on Post - Quantum Cryptography</a></li>

</ul>
</details>

**标签**: `#后量子密码`, `#NIST`, `#密码迁移`, `#网络安全`

---

<a id="item-tech-news-4"></a>
### [River-1-Base 宣称开放 2.66 万亿参数模型权重](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI 将 River-1-Base 介绍为一款拥有 2.66 万亿参数的开放权重模型。现有材料未提供模型架构、基准测试或独立验证结果。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 基础模型经过预训练，可用于续写文本或代码，通常尚未针对遵循指令或聊天进行专门调优。River-1-Base 的模型页面明确将其定位为基础模型，而非指令微调或聊天模型。

**「社区讨论」** 一位评论者引用了以共享模型使用轨迹换取免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的提议，认为公开这一条件有助于用户自行决定分享哪些内容。另一位评论者询问 River-1-Base 是否是参数规模最大的开放权重模型，但现有材料无法证实这一点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#large-language-models`, `#model-scale`, `#data-privacy`

---

<a id="item-tech-news-5"></a>
### [Grok 5 的架构与训练改进引发讨论](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

一篇题为《Grok 5》的帖子引发了关于模型架构、训练和安全防护的讨论。评论者引用页面称，Grok 5 是拥有 1.8 万亿参数的循环 Transformer，使用了 100 万亿 token 训练；但由于原文未提供，这些说法及模型的实际可用性无法核实。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「Что такое зацикленный трансформер」** В зацикленном трансформере одни и те же слои могут применяться к внутреннему представлению несколько раз, позволяя выполнять дополнительные вычисления без добавления отдельных слоёв. В комментариях утверждается, что Grok 5 использует такую архитектуру, но текст публикации для проверки недоступен.

**「社区讨论」** 一位评论者称页面上的图表显示，Grok 5 的训练速度约为 Grok 4.5 的 20 倍；这一数字同样无法从提供的材料中核实。另有评论者赞赏其训练流程改进，也有人认为模型应在防范严重危害的同时，减少对网络安全等正当工作的拒绝。

**标签**: `#large language models`, `#Grok`, `#model training`, `#AI safety`

---

<a id="item-tech-news-6"></a>
### [自复制程序接力据报串联 9,502 种语言](https://ghuntley.com/quine/) ⭐️ 7.0/10

据报道，一个自复制程序接力串联了 9,502 种编程语言，形成闭环。原文内容未提供，因此无法核实具体实现或语言统计。评论引用文章称，AI 编程代理可以借助离线沙箱和逐字节反馈，反复尝试编写冷门语言程序。

hackernews · ghuntley · 12月31日 13:55 · [社区讨论](https://news.ycombinator.com/item?id=51132740)

**「背景」** Quine（自复制程序）是运行后输出自身源代码的程序。Quine 接力则让不同语言的程序依次生成下一个程序，最后重新生成起点程序。

**「社区讨论」** 评论者 hnlmorg 质疑文章声称大语言模型能使用所有现存编程语言的说法，认为文档稀少或语法特殊的语言可能使模型出错。另一位评论者 mopierotti 认为，语言及其生态仍会塑造开发者的思维方式，因此语言经验并未失去意义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/mame/quine-relay">GitHub - mame/ quine - relay : An uroboros program with 100+...</a></li>
<li><a href="https://community.cadence.com/cadence_blogs_8/b/breakfast-bytes/posts/quines-self-reproducing-programs">Quines on Valentine&#x27;s - Breakfast Bytes - Cadence Blogs - Cadence...</a></li>

</ul>
</details>

**标签**: `#quine`, `#programming languages`, `#AI coding agents`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [知情人士称 Anthropic 拦截入侵尝试，未发现失窃](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

路透社援引一名知情人士称，Anthropic 检测并拦截了类似谷歌所遭遇的入侵尝试，未发现任何东西被窃取的迹象；源代码、客户和员工数据、模型及模型权重均未受影响。谷歌此前称，攻击者于 12 月 24 日至 25 日窃取了两款新发布的 Gemini 模型的代码。Anthropic 首席执行官 Dario Amodei 称，公司避开了本周的攻击，并计划在 1 月进一步提高安全工作的优先级。

telegram · zaihuapd · 12月31日 05:00

**「事件背景」** 此前，谷歌披露，攻击者于 12 月 24 日至 25 日窃取了两款新发布的 Gemini 模型的代码。

**标签**: `#Anthropic`, `#谷歌`, `#AI安全`, `#网络攻击`

---

<a id="item-tech-news-8"></a>
### [ReconX：逾 2000 个网站发现 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 称，截至 12 月 30 日，已在超过 2000 个网站发现 DarkSword、Coruna 等 iPhone 攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。据其报告，iPhone 用户打开受感染网页后，无需进一步点击或下载就可能遭入侵；DarkSword 针对 iOS 18.4 至 18.7.2，可读取信息、已存密码和加密钱包。ReconX 还称，攻击者正在针对 iOS 26，并曾在 iOS 26.0.0 上成功实施攻击；这些说法尚无独立验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 网页驱动式攻击可在用户访问含恶意代码的网页时触发，无须另行下载文件。攻击是否得手取决于设备的软件版本和漏洞利用是否成功。

**标签**: `#iOS security`, `#mobile exploits`, `#web security`, `#threat intelligence`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [消息称特朗普签署法案限制中国关联汽车](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 7.0/10

Telegram 频道援引路透社和美国国会称，特朗普签署法案，禁止中国关联汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续至 2042 年。该消息未提供法案名称，所附路透社报道尚未核实。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 美国国会议员此前对中国汽车涉及的国家安全和就业问题表达过担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.independent.co.uk/news/world/americas/donald-trump-chinese-cars-ban-congress-b3110471.html">Trump signs legislation banning Chinese cars ... | The Independent</a></li>

</ul>
</details>

**标签**: `#美国贸易政策`, `#中国汽车`, `#汽车产业`, `#中美关系`

---