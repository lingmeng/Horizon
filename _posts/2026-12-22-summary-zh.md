---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 41 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Aurora Silicon 推出 Apple Silicon Linux 测试版](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Sonnet 和 Opus 5.6 发布，预训练研究面临限制](#item-tech-news-2) ⭐️ 8.0/10
3. [Samba 修复匿名内存泄露漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenWrt 25.12.7 修复 uhttpd 未登录命令执行漏洞](#item-tech-news-4) ⭐️ 8.0/10
5. [研究模型估算 AI 对 2040 年前累计碳排放的影响](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 发布 GPT-6.2 Cyber](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 更新《Claude 宪法》，规范 AI 协作行为](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 试点限制新模型用于能力研究](#item-tech-news-8) ⭐️ 7.0/10
9. [Git 2.98 发布，为 3.0 版本铺路](#item-tech-news-9) ⭐️ 7.0/10
10. [IETF 个人草案提议弃用 TLS 1.2](#item-tech-news-10) ⭐️ 7.0/10
11. [MiniMax 与四家国产 EDA 企业合作，称 M4 完成芯片设计](#item-tech-news-11) ⭐️ 7.0/10
12. [堪萨斯州失业保险系统遭攻击，州长宣布紧急状态](#item-tech-news-12) ⭐️ 7.0/10
13. [SemiAnalysis：内蒙古数据中心承诺容量约 34GW](#item-tech-news-13) ⭐️ 7.0/10

**科技博客**
1. [利用 Amazon Ergo 的激活稀疏性加速解码](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [2026 年全球自然灾害保险损失下降](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Aurora Silicon 推出 Apple Silicon Linux 测试版](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora Silicon 推出了面向 Apple Silicon Mac 的 Linux 测试版，目标覆盖 M1 至 M6 芯片。现有材料未独立验证各机型的兼容性，用户体验也因型号而异。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** 在 Apple Silicon Mac 上运行 Linux，需要操作系统支持苹果芯片及相关硬件。此前，Asahi Linux 已开展这方面的移植工作；一位评论者认为该项目做出了开创性贡献。

**「社区讨论」** 一位用户称，其在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行早期版本的体验良好，包括续航和深度睡眠，但 M3 机型的游戏表现仍需优化。另一位 M6 Mac mini 用户则报告遇到显示和 GPU 相关问题，称其中部分问题后来已得到修复。

**标签**: `#Linux`, `#Apple Silicon`, `#ARM64`, `#Hardware Support`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [Claude Sonnet 和 Opus 5.6 发布，预训练研究面临限制](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic 发布了 Claude Sonnet 5.6 和 Opus 5.6，价格与前代相同；订阅用户在假日期间可获得双倍使用额度和一次免费额度重置。Anthropic 联合创始人 Sam McCandlish 表示，从下一款 Opus 模型开始，将禁止使用模型进行大语言模型预训练研究；公司内部研究模型不受这一限制。Anthropic 将限制归因于安全风险，而作者 Simon Willison 认为这也可能妨碍外部研究者追赶。

rss · Simon Willison · 12月21日 23:47

**「背景」** 预训练是大语言模型通过大量数据学习通用能力的阶段。Anthropic 此前表示，限制此类研究是为了降低训练效率突破加速危险 AI 扩散的风险；其内部研究模型不受同样限制。

**「使用影响」** 依赖 Claude 辅助预训练研究的外部研究者需要留意新限制；现有摘录未明确说明 Opus 5.6 是否已受该政策约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#large language models`, `#AI research`, `#model restrictions`

---

<a id="item-tech-news-3"></a>
### [Samba 修复匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15，修复 CVE-2026-125632 漏洞，评分为 CVSS 9.8。该漏洞影响自 3.4.0 起的版本，未经认证的攻击者每次请求最多可读取 8 KiB 服务器内存，可能窃取密码哈希，甚至接管域控制器。

telegram · zaihuapd · 12月22日 06:31

**「背景」** 在默认设置“restrict anonymous = 0”或设为 1 时，匿名 SMB 会话可以连接 IPC$，并通过 svcctl 管道查询 Spooler、NETLOGON 等内置服务。

**「管理员应对」** 管理员应更新至相应修复版本；如果怀疑已遭攻击，还应更换相关密码，因为更新不会使已泄露的密码失效。设置“restrict anonymous = 2”只能阻止匿名攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>

</ul>
</details>

**标签**: `#Samba`, `#安全漏洞`, `#内存泄露`, `#系统管理`

---

<a id="item-tech-news-4"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未登录命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 25.12.7 修复了 uhttpd 中一个 CVSS 评分为 9.8 的未登录命令执行漏洞。项目称，相关代码可追溯至 2013 年，所有带有 uhttpd-mod-ubus 的版本均受影响；以 root 身份执行命令目前仅在一个构建上得到演示。已停止支持的 24.10 版本没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 中提供路由器网页界面的 Web 服务器，uhttpd-mod-ubus 是其相关模块。此次漏洞涉及的代码可追溯至 2013 年；OpenWrt 默认防火墙不允许从互联网访问该服务。

**「用户影响」** 攻击者需要能够访问路由器网页界面；默认防火墙不允许从互联网访问该服务。受影响用户应升级到包含修复的版本，并注意限制网页界面的访问范围。

**标签**: `#OpenWrt`, `#漏洞修复`, `#路由器安全`, `#远程命令执行`

---

<a id="item-tech-news-5"></a>
### [研究模型估算 AI 对 2040 年前累计碳排放的影响](https://skepticalscience.com/ai-worse-for-climate.html) ⭐️ 7.0/10

据社区评论引用的一篇《自然·气候变化》论文，研究模型显示，到 2040 年，全球累计二氧化碳排放量相对于没有 AI 影响的基线，可能增加 11%，也可能减少 1.4%。结果取决于 AI 的增长速度和政策干预；这些是情景模拟，而非已测得的排放结果。原文及论文内容未随材料提供，研究细节尚无法核实。

hackernews · lurtbancaster · 12月22日 21:02 · [社区讨论](https://news.ycombinator.com/item?id=51013474)

**「背景」** AI 的气候影响既取决于数据中心使用的电力来源，也可能来自其在其他行业的应用，例如提高化石燃料开采效率。

**「社区讨论」** 有评论者认为，报道标题具有误导性，因为论文引用的模型范围也包括排放下降的情景。另一位评论者指出，讨论还涉及 AI 帮助提高化石燃料开采效率等间接影响，而不只是数据中心用电。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://yaleclimateconnections.org/2026/12/ai-is-worse-for-the-climate-than-previously-known-studies-find/">AI is worse for the climate than previously known, studies find</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#climate change`, `#carbon emissions`, `#energy policy`

---

<a id="item-tech-news-6"></a>
### [OpenAI 发布 GPT-6.2 Cyber](https://x.com/OpenAI/status/2135114759423078503) ⭐️ 7.0/10

据消息转述，OpenAI 发布网络安全模型 GPT-6.2 Cyber，并称其在漏洞利用发现、补丁编写和修复红队测试方面是该公司最佳模型。OpenAI 图表称，该模型在 ExploitBench Plus 的 Chrome 任意代码执行（ACE）测试中达到 82.7%；消息未提供测试方法或独立验证。OpenAI 还扩大了 GPT-6 Astra 和 GPT-6.1 Sol 的 Daybreak Blue alpha 测试，并计划在新年向防御方开放更多模型。

telegram · zaihuapd · 12月22日 00:46

**「背景」** 任意代码执行（ACE）指攻击者利用漏洞，让目标程序运行其指定的代码，通常受目标程序权限的限制。

**标签**: `#OpenAI`, `#AI 安全`, `#漏洞利用`, `#基准测试`

---

<a id="item-tech-news-7"></a>
### [Anthropic 更新《Claude 宪法》，规范 AI 协作行为](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新《Claude 宪法》，要求 Claude 与其他 AI 协作时识别可疑指令、报告不当行为，并在可能造成破坏前寻求人工确认。新规还要求 Claude 不盲从其他 AI、未经授权不擅自揭露问题，并在无法安全完成任务时停止工作。Anthropic 称，已停用一项允许模型在训练中行为异常的方法，因为它未能提升真实场景中的安全性；公司还设立了供 Claude 提出关切的内部渠道，并监测训练中的潜在压力迹象。消息未提供新规范实际效果的证据。

telegram · zaihuapd · 12月22日 03:08

**「背景」** 《Claude 宪法》描述了 Anthropic 希望通过训练塑造的 Claude 性格与行为。它表达的是训练目标，而非对模型实际表现的保证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude’s constitution \ Anthropic</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AI安全`, `#AI智能体`

---

<a id="item-tech-news-8"></a>
### [Anthropic 试点限制新模型用于能力研究](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic 称已完成一项 14 天等待期试点：新模型 Model 8 在此期间可用于安全工作，但暂停用于能力研究，以便为人类监督 AI 自我改进留出时间。公司公布的初步结果显示，约 0.3% 的用量直接流向受限研究，而上一代前沿模型启用头 14 天的相应比例约为 12%。Anthropic 称试点规则由公司自行制定和解释，未来可能延长等待期；相关立法对适用模型和用途的界限仍待明确。

telegram · zaihuapd · 12月22日 03:43

**「背景」** AI 自我改进通常指利用现有 AI 模型协助研发更强的模型；如果研发迭代加快，人类评估和监督的时间可能缩短。安全工作与能力研究的界限并不总是明确，因此等待期的实际范围取决于具体定义和执行。

**标签**: `#Anthropic`, `#AI 安全`, `#AI 治理`, `#模型自我改进`

---

<a id="item-tech-news-9"></a>
### [Git 2.98 发布，为 3.0 版本铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 改善了向大型仓库推送的速度，以及通过 alternates 共享对象的仓库性能；该版本包含 707 个非合并提交，git history 新增 squash 子命令。版本号从 2.56.1 跳至 2.98，以提示 Git 3.0 临近。按现有计划，2.99 之后将推出 3.0，新仓库默认使用 SHA-256 和 reftable，从源码构建则需要 Rust；发布时间尚未确定。

telegram · zaihuapd · 12月22日 05:53

**「背景」** Git 使用哈希标识仓库对象，并通过引用记录分支等位置；SHA-256 和 reftable 分别是对象哈希算法和引用存储格式。

**标签**: `#Git`, `#developer tools`, `#open source`, `#software releases`

---

<a id="item-tech-news-10"></a>
### [IETF 个人草案提议弃用 TLS 1.2](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

德累斯顿工业大学研究者 Muhammad Usama Sardar 提交了一份 IETF 个人草案，提议弃用 TLS 1.2，要求新应用改用支持后量子密码的 TLS 1.3。草案还提出，TLS 工作组将不再负责 TLS 1.2 的紧急安全修复；此前 RFC 9851 不为 TLS 1.2 增加后量子支持，但仍允许紧急修复。该提案尚非已获批准的标准变更。

telegram · zaihuapd · 12月22日 07:10

**「背景」** TLS 是用于保护网络通信的协议。此前，RFC 9851 冻结了 TLS 1.2 的功能扩展，不再为其增加后量子密码支持，但仍允许紧急安全修复。

**「兼容性影响」** 如果提案获得采纳，遵循新要求的应用将无法与仅支持 TLS 1.2 的对端直接建立 TLS 连接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.iana.org/assignments/tls-extensiontype-values">Transport Layer Security ( TLS ) Extensions</a></li>

</ul>
</details>

**标签**: `#TLS`, `#IETF`, `#后量子密码`, `#网络安全`

---

<a id="item-tech-news-11"></a>
### [MiniMax 与四家国产 EDA 企业合作，称 M4 完成芯片设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 宣布与华大九天、概伦电子、鸿芯微纳和芯和半导体合作，分别探索芯片设计智能体、模拟与数字芯片设计及封装方案。MiniMax 称，其 M4 模型调用七款国产 EDA 工具，完成了百万门级加速器从 RTL 到 55 纳米版图的设计，并通过 FPGA 验证，但尚未流片或完成签核。

telegram · zaihuapd · 12月22日 10:15

**「背景」** EDA（电子设计自动化）工具用于辅助芯片从寄存器传输级（RTL）逻辑描述到物理版图的设计。FPGA 验证可用于检查设计的逻辑功能，但不能替代流片前针对实际芯片版图的签核。

**标签**: `#AI agents`, `#electronic design automation`, `#chip design`, `#Chinese technology`

---

<a id="item-tech-news-12"></a>
### [堪萨斯州失业保险系统遭攻击，州长宣布紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利于 12 月 21 日宣布进入灾难紧急状态，并临时放宽失业金补报期限，以应对一起迫使失业保险系统下线的网络攻击。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄。攻击已得到控制，但系统全面恢复时间尚未确定。行政令称，30 多个州的失业保险系统受到此类攻击影响；报道将其描述为 AI 网络攻击，但未说明 AI 的具体用途。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 失业保险为符合条件的失业者提供经济援助，领取福利需要提交申领。此前，堪萨斯州规定的申领期限为两周。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ntd.com/kansas-governor-declares-disaster-emergency-after-ai-driven-cyberattack-on-unemployment-system_1192517.html">Kansas Governor Declares Disaster Emergency After AI-Driven ...</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#人工智能`, `#数据泄露`, `#政府信息系统`

---

<a id="item-tech-news-13"></a>
### [SemiAnalysis：内蒙古数据中心承诺容量约 34GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 估算，截至 11 月，内蒙古数据中心承诺容量约为 34GW，其中乌兰察布约占 25GW；全区已交付和在建容量各约 4GW。报告预计，2026 年至 2028 年间在运容量将增至三倍，但这一增长仍属预测。

telegram · zaihuapd · 12月22日 13:43

**「背景」** 吉瓦（GW）是功率单位，数据中心以吉瓦计的容量反映负荷规模，而非累计耗电量。发电充足并不意味着园区能直接获得相应供电，电力还需要通过输电线路和变电设施送达。

**「影响」** 报告认为，电力输送将制约数据中心扩张，并预计 2027 年供电偏紧：在建专用电力设施按规划可支撑 7.6GW 负载，仍不足以满足全部承诺容量。

**标签**: `#数据中心`, `#AI 基础设施`, `#电力供应`, `#内蒙古`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [利用 Amazon Ergo 的激活稀疏性加速解码](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity) ⭐️ 8.0/10

rss · vLLM Blog · 12月22日 00:00

**「背景」** Amazon Ergo 的混合专家层使用 ReLU² 激活函数，使许多送入专家下投影的输入恰好为零，但普通稠密内核仍会读取与这些零相乘的权重。作者在批大小为 16 的测试中发现，路由专家下投影的输入有 84%–97% 为零，因此有机会在不剪枝或微调的情况下减少解码时的权重读取。

**「方案」** 作者为 Hopper 和 Blackwell 设计实验性 vLLM 内核，只收集活跃通道对应的权重行，并分别处理 MXFP4 量化尺度：Hopper 在软件反量化时合并权重行，Blackwell 则预先将权重转换为 8 位格式以便打包。尽管 8 位权重读取更多数据，B300 在批大小 16 时仍只需 18.7 微秒，而 4 位方案需 25 微秒，因为前者更容易准备张量核心输入。集成位置同样关键：独立运行稀疏内核时，额外的数据整理等开销使 GB200 端到端解码慢了 10%–13%；将其嵌入融合执行流程后，B300 的整个专家层加速了 1.12–1.30 倍。在两台各配备 8 块 B200 的节点上，AgentX 的 4–32 个并发编程代理会话中，每用户解码速度提高 7%–10%；但当更多令牌进入同一专家时，可跳过的权重减少，大型解码步骤仍以稠密路径更快。

**「启示」** 作者认为，精确激活零值能转化为实际推理收益，但收益取决于量化格式、硬件输入准备成本和整体集成开销，而不只是少读了多少字节。该实验路径在拟议的 vLLM 实现中默认关闭。

**标签**: `#activation sparsity`, `#mixture of experts`, `#GPU kernels`, `#LLM inference`, `#quantization`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年全球自然灾害保险损失下降](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

瑞士再保险研究院估计，2026 年全球自然灾害保险赔付损失降至 900 亿美元，低于 2025 年的 1120 亿美元。

rss · CNBC Finance · 12月22日 05:53

**「背景」** 瑞再将损失下降主要归因于北大西洋飓风季异常平静；怡安高管威廉姆斯预计，保险商竞争和充足的承保能力将在 2027 年继续为亚洲多数地区的商业保险买家带来有利条件。

**「影响」** 怡安估计，2026 年前九个月全球自然灾害造成的 2040 亿美元经济损失中，约 55%没有保险保障，相关成本需由受灾方承担。

**标签**: `#insurance`, `#catastrophe losses`, `#war-risk premiums`, `#insurance coverage gap`

---