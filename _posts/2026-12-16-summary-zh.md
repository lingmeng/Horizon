---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 43 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [谷歌同意支付 10 亿美元并允许学校退出 AI 模式](#item-tech-news-1) ⭐️ 8.0/10
2. [美国四州起诉中美 AI 公司，寻求独立安全监管](#item-tech-news-2) ⭐️ 8.0/10
3. [Oracle 修复无需登录即可利用的 Oracle24Shell 漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [苹果与美光扩大美国制造内存合作](#item-tech-news-4) ⭐️ 7.0/10
5. [Google 推出 Gemini Live 1 和 Live Duplex 1](#item-tech-news-5) ⭐️ 7.0/10
6. [Redis 确认 26 个客户数据库的备份被盗](#item-tech-news-6) ⭐️ 7.0/10
7. [iOS 摄像头权限拒绝后仍可能被绕过](#item-tech-news-7) ⭐️ 7.0/10
8. [论文探讨将 Unix 动态链接器与 C 库解耦](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic：内部平台同时运行约 4.3 万个 Claude 智能体](#item-tech-news-9) ⭐️ 7.0/10
10. [谷歌发布 Gemini Decision 2 和 Lyria 4](#item-tech-news-10) ⭐️ 7.0/10
11. [Gemini 向免费 Mac 用户开放后台电脑操作](#item-tech-news-11) ⭐️ 7.0/10
12. [小米团队报告面向 6G 候选频段的低压氮化镓功放](#item-tech-news-12) ⭐️ 7.0/10

**科技博客**
1. [TikTok 的 OneTrans 生产推理服务](#item-tech-blog-1) ⭐️ 9.0/10
2. [Kimi K3.1 Pro 在 MI355X 上的分离式推理](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [苹果与美光达成美国内存生产协议](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌同意支付 10 亿美元并允许学校退出 AI 模式](https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/) ⭐️ 8.0/10

据路透社报道，谷歌同意在与美国联邦贸易委员会（FTC）的和解中支付 10 亿美元，并允许学校退出 AI 模式。现有材料未提供该模式的具体范围、退出条件或和解的其他条款。

hackernews · malshe · 12月16日 15:54 · [社区讨论](https://news.ycombinator.com/item?id=50921426)

**「背景」** 据报道，谷歌此前在未通知家长或教育工作者的情况下，将 Gemini 引入 K-12 学校，让数百万儿童能够使用这一聊天机器人。

**「社区讨论」** 一名评论者称，案件涉及未经父母同意向 13 岁以下用户推出 Gemini 聊天机器人，以及儿童数据收集问题；另一名评论者则认为投诉的法律依据薄弱，并提到了儿童数据收集变更的预先通知要求。这些说法无法从现有材料中独立核实。

<details><summary>参考链接</summary>
<ul>
<li>Google will pay $1 billion in a settlement with the Federal Trade ...</li>

</ul>
</details>

**标签**: `#Google`, `#AI regulation`, `#children&\#x27;s privacy`, `#education technology`, `#FTC`

---

<a id="item-tech-news-2"></a>
### [美国四州起诉中美 AI 公司，寻求独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长在罗德岛联邦地区法院起诉多家中美 AI 公司，指其竞相开发更先进的模型，却未妥善处理既有安全问题。被告包括 Anthropic、OpenAI、Meta、SpaceX、Alphabet、阿里巴巴、DeepSeek、月之暗面和智谱。四州要求法院强制实施独立安全监管、认定公司须为模型造成的损害担责并保护举报人；他们还申请初步禁令，要求在美国公司证明其系统足够安全前，禁止其训练或发布前沿模型。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 初步禁令是法院在案件审理期间可能作出的临时性命令，并非对诉讼的最终裁决。独立安全监管通常指由开发公司以外的机构参与监督，而非仅依赖企业自查。

**「影响」** 如果法院批准所申请的初步禁令，相关美国公司的前沿模型训练和发布将受到限制；目前这仍是诉讼请求，尚无法院裁决。

**标签**: `#AI 安全`, `#人工智能监管`, `#法律诉讼`, `#前沿模型`

---

<a id="item-tech-news-3"></a>
### [Oracle 修复无需登录即可利用的 Oracle24Shell 漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

据报道，Oracle 在 12 月关键补丁更新中修复了 Oracle XML DB 的高危漏洞 CVE-2026-127507（Oracle24Shell），未经认证的攻击者可通过网络在服务器上执行系统命令，CVSS 评分为 9.8。漏洞源于解析 HTTP 认证头时发生整数下溢并导致越界写，可通过默认 1521 端口的数据库监听器触发，且不会留下常规登录失败审计记录。受影响版本包括 19.3 至 19.32、21.3 至 21.24 和 23.4.0 至 23.26.3（含 Free 版）；目前尚无明确的在野利用报告，但已有技术分析和第三方利用代码。

telegram · zaihuapd · 12月16日 16:25

**「背景」** 整数下溢是运算结果低于整数类型所能表示的下限，可能导致程序错误判断数据长度。越界写则可能破坏预定范围外的内存，为执行恶意代码创造条件。

**「管理员应对」** 安全团队建议管理员将 19c 和 23ai 分别升级至 19.33 和 23.26.4 或更高版本，为 21c 安装 12 月补丁，并收紧 1521 端口的访问范围。9.2、10.2 等已停止支持的版本也存在同源底层缺陷，但不再获得常规补丁，应升级至受支持版本或严格限制网络访问。

**标签**: `#Oracle Database`, `#Security`, `#Remote Code Execution`, `#Vulnerability Patching`

---

<a id="item-tech-news-4"></a>
### [苹果与美光扩大美国制造内存合作](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) ⭐️ 7.0/10

苹果与美光宣布扩大合作，为蜂窝调制解调器提供美国制造的 LPDDR5X 内存。相关生产预计于 2028 年开始，目前尚未投产。

hackernews · frizlab · 12月16日 14:29 · [社区讨论](https://news.ycombinator.com/item?id=50920167)

**「背景」** LPDDR5X 是一种面向低功耗设备的动态随机存取存储器（DRAM）标准，用于临时存取运行中的数据，而非长期保存文件。

**「社区讨论」** 有评论者认为本地供应链有助于减少对其他国家的依赖，但也有人质疑，合作仅涉及调制解调器内存，是否足以支持苹果关于美国端到端芯片供应链的表述。

**标签**: `#Semiconductors`, `#Memory`, `#Supply Chains`, `#Apple`, `#Micron`

---

<a id="item-tech-news-5"></a>
### [Google 推出 Gemini Live 1 和 Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出面向生产环境语音代理的 Gemini Live 1，以及用于实时语音交互和屏幕共享的 Gemini Live Duplex 1。开发者可通过 Gemini API 使用 Gemini Live 1（gemini-live-1）；Gemini Live Duplex 1（gemini-live-duplex-1）可通过 Live Interactions API 使用 WebRTC 或 WebSocket 接入，并支持异步工具调用和 Google 搜索信息验证。两款模型均可在 Google AI Studio 中使用。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** 全双工语音通信允许双方同时发送和接收音频，而不必严格轮流说话。

**「社区讨论」** 一名用户报告称，使用 Gemini Live Duplex 1 对话几分钟后，音频开始落后于屏幕上的实时转录文本；该用户不确定问题是否仅出在 AI Studio 界面。

**标签**: `#Gemini`, `#voice AI`, `#real-time APIs`, `#AI agents`

---

<a id="item-tech-news-6"></a>
### [Redis 确认 26 个客户数据库的备份被盗](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 确认，一起安全事件导致 26 个客户数据库共 8.4 MB 的备份被盗。现有信息未说明攻击方式或影响的全部范围。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「背景」** Redis 数据库设有不同服务层级。该公司称，受影响的数据库属于入门级，其他层级未受到此次数据暴露的影响。

**「社区讨论」** 有评论者建议为临时访问令牌增加数据读取量限制，避免只需获取少量数据的令牌被用于下载大量历史数据，同时也指出这一机制可能难以实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident : Redis development systems | Redis</a></li>
<li>Security Incident: Redis development systems</li>

</ul>
</details>

**标签**: `#Redis`, `#security breach`, `#database backups`, `#data security`

---

<a id="item-tech-news-7"></a>
### [iOS 摄像头权限拒绝后仍可能被绕过](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 7.0/10

一篇关于 CVE-2026-86990 的文章报告称，iOS 应用在用户点击“不允许”后仍可能访问摄像头。评论者称，苹果已于 2026 年 10 月 26 日在 iOS 和 iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 及 visionOS 27.2 中修复该漏洞。由于未提供文章正文，漏洞的利用方式、影响范围及修复情况无法据此核实。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「漏洞背景」** 研究人员称，该漏洞利用了为苹果“测距仪”（Measure）应用创建的摄像头源令牌（sourceToken）：摄像头守护进程收到该令牌后，使用了测距仪的权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/">CVE-2026-86990: A Camera Permission Bypass on iOS - dbg.re</a></li>

</ul>
</details>

**标签**: `#iOS`, `#security vulnerabilities`, `#privacy`, `#camera permissions`

---

<a id="item-tech-news-8"></a>
### [论文探讨将 Unix 动态链接器与 C 库解耦](https://arxiv.org/abs/2612.23815) ⭐️ 7.0/10

一篇论文探讨将 Unix 动态链接器与 C 库解耦，为关注 Unix 二进制兼容性的系统开发者提供了一个研究方向。现有材料未说明论文的具体实现或实验结果，因此无法判断其实际兼容性收益。

hackernews · mfrw · 12月16日 14:01 · [社区讨论](https://news.ycombinator.com/item?id=50919789)

**「背景」** 动态链接器在程序运行前将共享库映射到内存，并处理符号解析和重定位。在类 Unix 系统中，它通常与 C 库紧密耦合，因此使用自带链接器的程序也需要自带 libc，而不能直接使用系统版本。

**「社区讨论」** 一位评论者认为，论文应将 Windows NTDLL 及其 Native API 中的分层设计作为相关先前工作加以讨论。另一位评论者提到 ClickHouse 正尝试让静态构建的程序通过 dlopen 加载 CUDA 库，但表示该方案尚未证明可行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.23815">Decoupling the Unix Dynamic Linker from the C Library</a></li>

</ul>
</details>

**标签**: `#dynamic linking`, `#Unix`, `#C library`, `#binary portability`

---

<a id="item-tech-news-9"></a>
### [Anthropic：内部平台同时运行约 4.3 万个 Claude 智能体](https://www.anthropic.com/institute/scaling-agents) ⭐️ 7.0/10

Anthropic 报告称，截至 2026 年 10 月，其最常用的内部智能体平台上约有 4.3 万个 Claude 智能体同时运行，同期公司约有 5300 名员工，约四分之三的智能体以至少 10 个为一组协同工作。公司称，从 3 月到 10 月，内部智能体成功处理复杂开放性工作的比例从 5% 升至 41%。Anthropic 还称，这些智能体一个下午就能完成相当于整个 3 月份的工作量；在一项模拟 AI 研发的测试中，20 个智能体组成的团队用约一半时间，就达到了 5 个智能体团队对模型训练步骤的加速效果。这些数据由 Anthropic 自行报告，评测方法和任务细节有限。

telegram · zaihuapd · 12月16日 03:55

**「背景」** AI 智能体是围绕目标执行多步骤任务、并可借助工具的模型系统。多智能体协作通常将任务分配给多个智能体处理，再汇总各自的结果。

**标签**: `#AI智能体`, `#多智能体系统`, `#Anthropic`, `#AI研发`

---

<a id="item-tech-news-10"></a>
### [谷歌发布 Gemini Decision 2 和 Lyria 4](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2) ⭐️ 7.0/10

谷歌发布决策模型 Gemini Decision 2，面向多模态和长文本评估；据消息，其 Artificial Analysis 决策指数得分从上代的 66 分升至 79 分，API 端到端延迟降至 120 至 170 毫秒。单次请求可针对同一材料评估数百个问题，共享输入只计费一次，价格仍为每百万输入 Token 0.10 美元，输出免费。谷歌同时推出音乐模型 Lyria 4，支持按时间轴规划速度、配器和歌词，生成 45 秒至 5 分钟、采样率为 48 kHz 的歌曲。用户还可通过对话指令局部修改歌词或乐器、保留原唱重编伴奏，或将 15 秒哼唱扩展成完整歌曲。

telegram · zaihuapd · 12月16日 05:08

**「背景」** 决策模型用于针对给定问题或标准评估材料，可用于批量评分等任务。音乐制作中的分轨（stem）是将人声或乐器等音频元素分开保存的音轨，便于单独编辑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.testingcatalog.com/google-releases-gemini-decision-2-with-faster-scoring/">Google releases Gemini Decision 2 with faster scoring</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/">Lyria 4 launches in Google Flow Music</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#model evaluation`, `#multimodal AI`, `#music generation`

---

<a id="item-tech-news-11"></a>
### [Gemini 向免费 Mac 用户开放后台电脑操作](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) ⭐️ 7.0/10

Google 宣布为 Mac 和 Windows 版 Gemini 推出免费更新：Mac 端的 Computer Use 向免费账户开放，可在后台填写网页表单、比较运费报价或编辑照片，用户仍可使用屏幕和鼠标。Gemini 还可连接 Apple Mail、Notes 和 Calendar 等应用，并将笔记、CSV 或文件夹转为文档、演示文稿和网页应用。Windows 端新增 Alt+G 迷你聊天和共享窗口功能。文件夹访问在部分地区受限；Computer Use 英文版仅在美国、印度、日本和韩国提供。

telegram · zaihuapd · 12月16日 05:43

**「背景」** Gemini Mac 版的 Computer Use 于 11 月推出时需要 Google AI 订阅。该功能通过后台窗口执行滚动、点击和输入等操作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5google.com/2026/12/15/gemini-mac-messages-mail/">Gemini for Mac gets Messages, Mail, and other app integrations</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#AI 代理`, `#Computer Use`, `#Mac`, `#Windows`

---

<a id="item-tech-news-12"></a>
### [小米团队报告面向 6G 候选频段的低压氮化镓功放](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

小米技术称，其手机射频团队与苏州能讯高能半导体、香港科技大学合作的论文入选 IEDM 2026，报告了一款覆盖 U6G 候选频段 6.425–7.125 GHz 的低压氮化镓射频功放芯片。在 10 V 供电、连续波测试条件下，该芯片实现了 57% 的功率附加效率和 39 dBm 的饱和输出功率。小米表示，这项设计针对传统氮化镓器件电压较高、难以适配手机供电的问题进行了优化；目前披露的是研究结果，并非手机搭载或 6G 标准已确定。

telegram · zaihuapd · 12月16日 13:37

**「背景」** 射频功率放大器用于在无线信号发射前提高其功率。传统氮化镓功放所需电压较高，较难适配手机供电条件。

**标签**: `#6G`, `#GaN`, `#RF power amplifiers`, `#mobile hardware`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [TikTok 的 OneTrans 生产推理服务](https://vllm.ai/blog/2026-12-16-vllm-gr-onetrans-production-serving) ⭐️ 9.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** TikTok 电商的 OneTrans 根据用户历史检索商品等内容：每次输入数千个 token，仅解码三个语义 ID 位置，却要返回约千个候选。作者指出，这种负载既要求高吞吐，也受严格的尾延迟限制，因此请求处理、缓存命中和排队开销都很重要。

**「方案」** vLLM-GR 使用二进制数组和 gRPC 减少对象构造与序列化；在单张 H20、随机初始化模型的测试中，平均客户端往返延迟从 HTTP/JSON 的 152 毫秒降至 114 毫秒。代理按用户 ID 一致性哈希路由以复用缓存，仅在副本过载时有限分流；副本内 GPU 共享队列和主机内存中的前缀 KV，并逐层异步恢复，以兼顾批处理和缓存局部性。批处理器优先处理较新的请求并淘汰超时请求，代理则可在过载或 RPC 失败时回退到预计算候选。模型权重逐个工作进程滚动更新，商品目录通过双缓冲切换；结果缓存和 KV 缓存按版本失效或隔离。作者报告，结果缓存直接服务 30%–50% 的请求，其余请求中前缀缓存复用 35%–60% 的输入 token；共享内存缓存和批处理器主要仍在生产分支。

**「启示」** 作者认为，实时推荐推理的效率来自缓存局部性、批处理和过载保护的协同，而非单独优化 GPU 计算。

**标签**: `#generative recommendation`, `#inference serving`, `#KV caching`, `#overload protection`, `#production systems`

---

<a id="item-tech-blog-2"></a>
### [Kimi K3.1 Pro 在 MI355X 上的分离式推理](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** 多轮智能体反复处理长历史，既需要大量缓存空间，也要求生成时快速输出。作者指出，在单个八卡节点上耦合预填充和解码，会迫使两阶段共用并行布局与显存，限制低并发效率和高并发容量。

**「方案」** 作者将两阶段拆到不同节点：预填充按序列分片以容纳长上下文，解码则按目标选择低延迟复制或高吞吐分片，并通过 RDMA 传递缓存。每节点约 1.8 TB 的主机内存组成共享缓存，配合短预填充优先调度和负载感知路由，在 c264 测试中提供了 62.2% 的查询预填充令牌。预填充启用专家并行后曾使 128K 基准变慢 11%；复制部分权重以消除通信、再使用 4 位计算后，中位耗时从 420 秒降至 358.1 秒，显存去重则补偿了权重复制的容量开销。AgentX 测试中，四个交互速度重叠点的每美元总令牌数比单节点插值基线高 21.9%—48.4%；c264 达 6310 万令牌/美元，而 c8 的生成速度达每用户 335.3 令牌/秒，但其 P90 首令牌延迟为 27.6 秒。成本按每 GPU 小时 1.50 美元估算且计入缓存输入；吞吐测试使用合成接受率，每个配置仅运行一次、每次一小时。

**「启示」** 作者认为，提升推理性价比需要联合调整阶段并行、通信、缓存和显存，而非只优化单个内核；吞吐、流式速度与排队延迟之间仍有明确取舍。

**标签**: `#LLM inference`, `#disaggregated serving`, `#GPU optimization`, `#KV caching`, `#vLLM`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [苹果与美光达成美国内存生产协议](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 8.0/10

据 MacRumors 报道，苹果与美光达成 85 亿美元协议，美光计划从 2028 年起在美国弗吉尼亚州为苹果未来的 5G 调制解调器生产内存。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 苹果的自研 5G 调制解调器用于连接移动通信网络，配套内存将集成到调制解调器中。

**「影响」** 美光还计划至少投入 10 亿美元扩建当地工厂，该项目预计将支持超过 3100 个岗位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American‑made memory</a></li>

</ul>
</details>

**标签**: `#苹果`, `#美光`, `#半导体制造`, `#供应链`, `#美国投资`

---