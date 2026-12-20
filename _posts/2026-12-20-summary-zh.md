---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 26 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [OpenAI 研究：Codex 用户常不清楚智能体操作](#item-tech-news-1) ⭐️ 8.0/10
2. [文章称获取 Gemini 聊天标题实时信息流](#item-tech-news-2) ⭐️ 7.0/10
3. [TypeScript Content Mapper API 引发讨论](#item-tech-news-3) ⭐️ 7.0/10
4. [SemiAnalysis：内蒙古数据中心承诺容量约 34GW](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI 介绍 ChatGPT 智能 UI](#item-tech-news-5) ⭐️ 7.0/10
6. [消息称 OpenAI 证明 BSD 秩猜想](#item-tech-news-6) ⭐️ 7.0/10
7. [国安部称 Optimizely 漏洞影响 178 个机构网站](#item-tech-news-7) ⭐️ 7.0/10
8. [Emby 字幕转换接口被曝存在远程代码执行漏洞](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [高通确认缩减全球员工规模](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 研究：Codex 用户常不清楚智能体操作](https://thenextweb.com/news/openai-codex-research-decisions-human-oversight-study) ⭐️ 8.0/10

OpenAI 在《Staying in the loop》研究中称，94 名研究人员就自己近期的 Codex 会话回答了 540 道选择题，其中 43% 的情况下表示不知道智能体做了什么；在尝试作答的题目中，正确率为 45%。研究分析了 4 月至 11 月的 15 万个内部上下文窗口，发现 Codex 的最终回答只提及不到一半的设计决策。OpenAI 表示，许多实验风险较低，重要结果会经过额外检查。

telegram · zaihuapd · 12月20日 16:56

**「背景」** Codex 是一种可协助研究人员执行任务的 AI 智能体，在设计实验时可能自行作出研究设计决策。人工监督的一项挑战是让研究人员了解这些决策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/human-oversight-of-ai-research/">Staying in the loop: Measuring human oversight of ... - OpenAI</a></li>

</ul>
</details>

**标签**: `#Codex`, `#AI 编码智能体`, `#人工监督`, `#可观测性`

---

<a id="item-tech-news-2"></a>
### [文章称获取 Gemini 聊天标题实时信息流](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 7.0/10

一篇技术文章声称，作者获取了 Gemini 用户聊天标题的实时信息流，可能涉及隐私数据暴露。由于未提供文章正文，目前无法核实受影响用户的范围、暴露方式或问题是否已修复。

hackernews · sdko · 12月20日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50980867)

**「技术背景」** Punctual 是一项内部通知服务，用于在长时间运行的 AI 任务完成时向浏览器推送状态更新。研究者发现，Gemini 的标题更新请求可以按账号过滤，但过滤条件本身并不等同于访问权限校验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://paul.koeck.dev/writeups/gemini-chat-titles">How I Got a Live Feed of Everyone ’ s Gemini Chat Titles | Paul Koeck</a></li>
<li><a href="https://aigovernance.com/news/gemini-chat-titles-were-publicly-streamed-without-authentication">Gemini Chat Titles Were Publicly Streamed Without…</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#privacy`, `#data exposure`, `#AI security`

---

<a id="item-tech-news-3"></a>
### [TypeScript Content Mapper API 引发讨论](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

一篇文章介绍了所谓的 TypeScript Content Mapper API，并引发了关于类型安全集成和开发工具的讨论。由于未提供文章正文，无法核实该 API 的具体功能、适用版本或可用性。

hackernews · colinmcd · 12月20日 07:48 · [社区讨论](https://news.ycombinator.com/item?id=50974454)

**「背景」** TypeScript 在 JavaScript 基础上提供静态类型检查，但 SQL、GraphQL 等文件使用不同的语法，不能直接按 TypeScript 代码进行类型检查。

**「社区讨论」** 有评论者认为，SQL 映射器可能减少对 ORM 的需求，或简化 ORM 的实现；另有评论者将其与 Java 工具 Manifold 相比较，称后者支持类型安全的内联 SQL 等功能。这些观点和功能描述尚未得到本文所提供资料的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://colinhacks.com/essays/typescript-content-mappers">TypeScript&#x27;s new Content Mapper API is a big deal</a></li>

</ul>
</details>

**标签**: `#TypeScript`, `#developer tooling`, `#type systems`, `#SQL`

---

<a id="item-tech-news-4"></a>
### [SemiAnalysis：内蒙古数据中心承诺容量约 34GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 根据数据中心模型估计，截至 11 月，内蒙古数据中心承诺容量约为 34GW，其中乌兰察布约占 25GW。全区约 4GW 已交付、4GW 在建、7GW 已公布建设时间表，其余仍处于土地或电力指标申请等早期阶段。该机构预计，2026 年至 2028 年实际运行容量将增至三倍，但这并非已实现的增长。

rss · Semianalysis · 12月20日 05:34

**「背景」** 此前广泛引用的数字显示，截至 6 月，乌兰察布的数据中心容量为 12.5GW。SemiAnalysis 此次在走访乌兰察布和和林格尔两个数据中心枢纽后，给出了基于自下而上模型的更高估计。

**「供电影响」** SemiAnalysis 认为，内蒙古电力资源虽充足，将电力输送至数据中心园区仍是瓶颈。当地正在建设的专用电力设施计划全部建成后支持 7.6GW 数据中心负荷；该机构预计 2027 年供电将趋紧，要满足全部承诺容量还需进一步扩建。

**标签**: `#data centers`, `#AI infrastructure`, `#China`, `#power capacity`

---

<a id="item-tech-news-5"></a>
### [OpenAI 介绍 ChatGPT 智能 UI](https://openai.com/index/how-we-built-intelligent-ui/) ⭐️ 7.0/10

OpenAI 介绍了 ChatGPT 的 Intelligent UI（智能 UI）系统，称模型可为回答生成专属界面，而不局限于文本，例如通过图示解释概念或搭建任务工具。OpenAI 表示，界面会根据用户和当前任务个性化生成，支持文字、语音或触控交互；所给资料未说明其适用范围或开放情况。

telegram · zaihuapd · 12月20日 00:01

**「背景」** 与只输出文本的聊天回答不同，生成式界面可以将回答组织成图示或交互工具。OpenAI 的技术介绍称，Intelligent UI 使用新的响应格式、服务端编译器、客户端运行时和平台原生渲染器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/how-we-built-intelligent-ui/">How we built Intelligent UI in ChatGPT | OpenAI</a></li>

</ul>
</details>

**标签**: `#ChatGPT`, `#生成式界面`, `#人机交互`, `#多模态交互`

---

<a id="item-tech-news-6"></a>
### [消息称 OpenAI 证明 BSD 秩猜想](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 7.0/10

一则 Telegram 消息称，OpenAI 于 12 月 19 日发表论文，证明了有理数域上所有椭圆曲线的 Birch–Swinnerton-Dyer（BSD）猜想秩等式：有理点群的秩等于对应 L 函数在 s=1 处的零点阶数。消息还称，成果包括数域上阿贝尔簇的 Tate–Shafarevich 群有限性、有理数域上椭圆曲线 L 函数的黎曼猜想，以及全局函数域上的完整 BSD 公式。消息称 GitHub 上公开了覆盖上述结果的 Lean 形式化材料，但不包括高阶对称幂的推广；现有材料无法核实这些证明是否成立，也无法确定 Lean 验证的是完整证明还是仅对命题进行了形式化。

telegram · zaihuapd · 12月20日 01:54

**「背景」** BSD 猜想将椭圆曲线上有理点群的秩与其 L 函数的行为联系起来；秩等式是千禧年大奖问题的内容，而完整猜想还涉及 L 函数的首项。Lean 是形式化证明助手；用 Lean 表述数学命题，与完整证明通过机器检查并不等同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof">OpenAI calls its Birch and Swinnerton-Dyer proof ‘raw ...</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#formal verification`, `#Lean`, `#mathematics`

---

<a id="item-tech-news-7"></a>
### [国安部称 Optimizely 漏洞影响 178 个机构网站](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 7.0/10

中国国家安全部称，攻击者利用网站优化平台 Optimizely 的漏洞，通过其官方 CDN 向 BBC、CNN、汇丰银行、Zoom、宜家等 178 个机构的官网注入恶意代码。国安部表示，受影响网站的服务器未被攻破，恶意载荷在事发当日被改写 26 次。链上记录显示攻击者钱包收到多笔加密货币，但流向攻击者服务器的银行卡号和登录凭据数量仍不清楚。

telegram · zaihuapd · 12月20日 03:02

**「背景」** 网站优化平台可通过内容分发网络（CDN）向接入网站提供由访客浏览器执行的第三方脚本。这类脚本是网站供应链的一部分，即使网站自身服务器未被攻破，其访客也可能受到恶意脚本影响。

**「影响」** 此次披露显示，即使网站自身服务器未被攻破，通过第三方 CDN 加载的脚本也可能使访客面临恶意代码风险；目前尚不清楚凭据和银行卡信息的泄露规模。

**标签**: `#supply-chain security`, `#Optimizely`, `#malicious JavaScript`, `#data theft`

---

<a id="item-tech-news-8"></a>
### [Emby 字幕转换接口被曝存在远程代码执行漏洞](http://4.10.2.0/) ⭐️ 7.0/10

消息称，Emby Server 的未授权字幕转换接口存在参数注入漏洞，特制请求可能影响 FFmpeg 内置的 AC-4 解码器，导致堆越界写。消息还称，有人在 Emby Server 4.10.2.0 上验证了无需凭据的利用链，最终能以服务用户身份执行代码。来源未提供安全通告链接、漏洞编号或修复信息，上述主张及完整受影响版本范围尚待核实。

telegram · zaihuapd · 12月20日 11:18

**「背景」** Emby Server 使用 FFmpeg 处理媒体，字幕转换是其中的一项功能。参数注入是指外部输入被程序当作选项解析，从而改变程序行为；它不一定涉及直接执行 Shell 命令。

**「潜在影响」** 如果漏洞属实，HTTP 端口可被访问的部署可能面临未授权攻击；管理员可考虑限制该端口的访问范围，并关注官方修复信息。

**标签**: `#Emby Server`, `#安全漏洞`, `#远程代码执行`, `#FFmpeg`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [高通确认缩减全球员工规模](https://finance.sina.com.cn/tech/roll/2026-12-18/doc-inkeqcuh5979175.shtml) ⭐️ 7.0/10

高通确认正在缩减全球员工规模，但未公布裁员人数；知情人士称，调整涉及约 7%的员工，将持续至 2027 年 2 月。

telegram · zaihuapd · 12月20日 09:08

**「背景」** 美国媒体此前报道称，高通计划在加州削减 517 个岗位；该公司上季度手机芯片收入为 51.37 亿美元，同比下降 26%。

**标签**: `#高通`, `#全球裁员`, `#半导体`, `#手机芯片`

---