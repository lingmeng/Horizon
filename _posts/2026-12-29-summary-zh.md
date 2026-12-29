---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 32 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [报告称 glibc 存在长达 26 年的本地提权漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [GitHub 仓库涉及朗兰兹互反律与广义黎曼猜想](#item-tech-news-2) ⭐️ 7.0/10
3. [谷歌测试环境遭入侵，两款 Gemini 模型代码被复制](#item-tech-news-3) ⭐️ 7.0/10
4. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-4) ⭐️ 7.0/10
5. [Telegram 开源 TinyASR，支持 75 种语言](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX 据报申请部署 605 颗 Lunarlink 卫星](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的分布式推理](#item-tech-blog-1) ⭐️ 8.0/10
2. [MiniCPM-o 5.5 的全双工工具调用](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime 0.4.0：跨硬件的强化学习训练优化](#item-tech-blog-3) ⭐️ 7.0/10
4. [vLLM-Omni 的 Cloud TPU 图像与视频生成后端](#item-tech-blog-4) ⭐️ 5.0/10

**财经新闻**
1. [RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-1) ⭐️ 7.0/10
2. [六部门印发城市基础设施“十五五”规划](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [报告称 glibc 存在长达 26 年的本地提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一份报告称，glibc 中存在一个长达 26 年的漏洞，可让本地用户无需密码提权至 root。现有材料未说明受影响版本、利用前提或修复是否可用。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是许多 Linux 系统使用的 C 标准库，负责提供程序所需的基础功能。设置了 setuid 位的程序可以以文件所有者的权限运行，因此其对环境变量等外部输入的处理需要格外谨慎。

**「社区讨论」** 评论者 BoppreH 认为，问题涉及多处字符串处理，包括特权环境变量黑名单遗漏 OUTPUT\_CHARSET，以及 UTF-7 编码改变字符串长度。这些是评论者对技术细节的分析，现有材料不足以独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#privilege escalation`, `#character encoding`

---

<a id="item-tech-news-2"></a>
### [GitHub 仓库涉及朗兰兹互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 7.0/10

一个 GitHub 仓库以“数域上 GL\_n 的朗兰兹互反律与广义黎曼猜想”为题，引发了数学界开放问题可能受到影响的讨论。现有材料未能证实仓库内容已经通过验证，也无法确认作者身份。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领研究数论中伽罗瓦表示与自守形式之间的联系。大黎曼猜想将黎曼猜想推广至自守 L 函数，断言这些函数的非平凡零点都位于实部为二分之一的直线上。

**「社区讨论」** 一位评论者认为，如果仓库中的结果经得起检验，它可能涉及朗兰兹互反律、数域上椭圆曲线的模性等多个开放问题；这些影响目前仍是其判断。另一位评论者根据文本换行等相似之处推测作者与 Alpoge 或其合作者有关，但这一推测尚未得到证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#Langlands program`, `#Riemann hypothesis`, `#open problems`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被复制](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

据所提供的报道，谷歌称，12 月 24 日至 25 日，攻击者利用与员工凭据相关的漏洞，入侵一个独立云测试环境，复制了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的模型代码。谷歌表示已阻断访问，目前没有迹象表明模型被篡改，或客户、用户及训练数据遭到未授权访问；未发布的下一代模型也未受影响。谷歌称正配合执法部门调查。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 测试环境通常用于验证软件或模型，而不直接影响生产系统。获取模型代码并不必然意味着获取模型权重；谷歌的通报摘录未说明被复制代码的具体组成。

**「社区讨论」** 有评论者认为，现有说法尚不清楚被复制的“模型代码”具体包含什么，并猜测可能涉及推理引擎；这一猜测未获证实。另一名评论者关注，即使谷歌采用了零信任和安全密钥等防护措施，员工凭据仍可能成为入侵途径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#security incidents`, `#AI models`, `#data exfiltration`, `#Google`

---

<a id="item-tech-news-4"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡智算集群，宣称支持训练超过 10 万亿参数的 AI 模型。官方称该集群采用十万卡单体液冷超节点设计，AI 算力为 240 EFLOPS，系统内存为 25 PB、存储为 350 PB，系统功率为 185 MW，运行稳定性超过 95%；这些指标尚无独立验证或实际部署细节。同时发布的 AI 训练套件包括训练诊断工具 KUAE Insight 和性能仿真工具 SimuMax 等，支持强化学习常用框架。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 摩尔线程此前发布的 KUAE Training Suite v2.2.0 整合了训练框架、AI 基础软件和辅助工具，覆盖预训练与后训练；公司称其支持万卡规模的万亿参数模型训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.mthreads.com/news/98">摩尔线程发布KUAE Training Suite v2.2.0，构建万卡万亿模型工厂训练...</a></li>

</ul>
</details>

**标签**: `#AI 基础设施`, `#GPU 集群`, `#大模型训练`, `#摩尔线程`

---

<a id="item-tech-news-5"></a>
### [Telegram 开源 TinyASR，支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

据报道，Telegram 在 GitHub 和 Hugging Face 发布了开源语音识别库 TinyASR，提供覆盖 75 种语言的 INT4 量化 Zipformer 模型，每个模型约 30–38 MiB。模型可在手机、电脑和通过 WebAssembly 的浏览器中运行，并可免费用于个人项目。创始人 Pavel Durov 声称其排名和端侧识别表现领先，但报道未提供评测数据，无法验证这些说法。

telegram · zaihuapd · 12月29日 16:11

**「背景」** INT4 量化通过用 4 位整数表示模型参数来减小模型体积。端侧语音识别则在手机或电脑等设备上完成语音转文字，不必依赖云端处理。

**标签**: `#语音识别`, `#开源模型`, `#端侧 AI`, `#模型量化`, `#WebAssembly`

---

<a id="item-tech-news-6"></a>
### [SpaceX 据报申请部署 605 颗 Lunarlink 卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

据转述，SpaceX 已向美国联邦通信委员会（FCC）提交 Lunarlink 申请，计划部署 605 颗卫星，为月面及往返地月的航天器提供通信服务；申请及部署前景尚未得到独立核实。计划中，288 颗卫星位于月球轨道，317 颗位于地月空间，为星舰等航天器中继通信。环月部分拟设最多 10 个轨道层，高度为 300 至 1800 公里，并在 300 公里以下增设月面成像层。卫星拟由星舰发射，主要通过光学链路回传并连接星链网络，单颗设计寿命为 5 年。

telegram · zaihuapd · 12月29日 16:39

**「背景」** 月球背面无法与地球直接视距通信，因此需要中继卫星转发信号。地月空间中的中继节点也可为航天器提供通信链路。

**「影响」** 若获批并建成，拟议网络将为月面任务提供月球车遥控和载人航天器数据传输支持，数据计划通过光学链路接入近地轨道星链网络，再回传地球。目前该系统仍处于申请阶段，尚不能作为现成服务使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.thedefensenews.com/news-details/SpaceX-Seeks-FCC-Approval-for-605-Satellite-Lunarlink-Network-Around-the-Moon/">SpaceX Seeks FCC Approval for 605-Satellite Lunarlink Network ...</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#卫星通信`, `#月球探索`, `#光学通信`, `#航天硬件`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的分布式推理](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是联合生成视频和立体声音频的 4820 亿参数扩散模型：它将音视频放入同一序列，反复去噪，使声音能够参考画面中的动作。模型的专家权重和长视频序列分别带来显存与注意力计算压力，因此 vLLM-Omni 团队需要同时处理分布式路由、精度和数据传输。

**「方案」** 团队按路由头切分混合专家模型，让八张 GPU 各自持有两个头的完整专家池；设备间交换的是专家选择前和结果归并后的激活值，避免通信量随每头选中的八个专家倍增。在八张 B300 的单次咖啡馆视频测试中，仅将 FlashInfer 路由专家从 BF16 量化到 NVFP4，峰值显存从 173.42 降至 89.41 GiB，耗时从 113.36 降至 111.58 秒，但相对原生 BF16 的平均 RGB 误差增至 7.23，音频质量和口型同步未评分。针对注意力，Sol-Attn 对部分视频块使用摘要，音频、文本和参考输入仍保持稠密；约 9.4 万 token 的随机输入算子测试中，它在两款 RTX GPU 上比稠密注意力快 3.31—3.55 倍。在八张 H100 的四秒视频诊断中，Sol-Attn 虽使部分权重预取未能及时完成，服务时间仍从 62.16 降至 39.81 秒；这说明计算加速与权重卸载的收益需要一起衡量。

**「启示」** 作者认为，运行这一规模的多模态扩散模型需要协同设计专家路由、注意力和权重放置，而非依赖单一优化。量化和近似注意力可能改变输出，单次计时及算子级结果也不能替代全面的质量与性能验证。

**标签**: `#mixture-of-experts`, `#diffusion-model-inference`, `#distributed-inference`, `#quantization`

---

<a id="item-tech-blog-2"></a>
### [MiniCPM-o 5.5 的全双工工具调用](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在实时语音会话中，模型可能一边听用户说话一边请求工具；如果客户端等到收到语音才检查事件，就可能漏掉调用。MiniCPM-o 5.5 为每秒输入分别决定是否说话和调用工具，两者可以同时发生，也可以都不发生。

**「方案」** 作者解释，模型先生成供语音合成使用的“口语槽”，再生成用于推理和工具调用的“非口语槽”；未完成的调用可跨输入单元续写。完整调用经服务端校验后发给客户端，应用仍需检查权限和当前状态，并异步执行、用 call\_id 匹配结果；迟到的结果只能影响后续回复，不能改变已生成的语音。部署也受内存约束：按每秒一帧 720p 视频和一秒音频计算，一分钟的媒体嵌入约增加 89 MiB KV 缓存，BF16 路由专家权重则占 60 GiB；双 80 GB H100 部署需显式选择 TP2 配置。OpenBMB 在 100 项任务、三次运行中报告工具调用 Action Pass@1 为 42.8%、Task Pass@1 为 37.0%；文章没有提供独立的服务性能测量，且写作时本地权重尚待发布。

**「启示」** 作者呈现的全双工工具调用不仅是模型能力，也依赖客户端正确处理并发事件、延迟结果与中断，以及服务端对长期会话内存的管理。

**标签**: `#full-duplex AI`, `#tool calling`, `#multimodal inference`, `#vLLM-Omni`, `#model serving`

---

<a id="item-tech-blog-3"></a>
### [vime 0.4.0：跨硬件的强化学习训练优化](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 强化学习训练需要反复生成样本并更新策略；随着集群扩大，调度、权重同步和长序列重算都可能拖慢训练。训练器与生成引擎的概率不一致，以及任务中断后的重复计算，也会影响训练可靠性。

**「方案」** vime 0.4.0 将异步生成任务分发到多个节点，由全局调度器汇总完成的样本组，同时在权重更新期间保留请求状态和 KV 缓存；作者在 32 个 NPU 的长响应测试中，相比单工作节点基线测得端到端吞吐提高 19.22%。权重同步则通过逐位比较分片，只传输变化的值及索引：Qwen3-30B-A3B 测试中，平均传输量从 56.87 GiB 降至 0.38 GiB，同步时间从 31.63 秒降至 12.58 秒，但测量仅覆盖初始同步后的三次更新。在线推测解码让较小的草稿模型随策略训练并更新，先提出候选 token，再由主模型验证；在 8 张 GPU、30 轮 GRPO 测试中，DSpark 将生成阶段加速 2.02 倍，完整训练步骤加速 1.21 倍。为排查概率偏差，新工具分别检查初始权重同步，并固定输入输出序列以定位首个概率分歧；恢复机制则可续接部分生成、重启故障引擎并复用已保存的样本和评分。统一的加速器接口还支持原生 Ascend NPU，并改进 AMD ROCm 支持。

**「启示」** 作者认为，强化学习训练的效率和可靠性需要同时改进生成调度、权重传输与一致性诊断，而不只是加快单次推理。所报告的收益取决于具体模型、硬件和工作负载。

**标签**: `#reinforcement learning`, `#distributed training`, `#speculative decoding`, `#weight synchronization`, `#fault tolerance`

---

<a id="item-tech-blog-4"></a>
### [vLLM-Omni 的 Cloud TPU 图像与视频生成后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 面向文本、图像、视频和音频模型提供服务；作者推出 vllm-omni-torchtpu 0.34.0，希望将这一服务栈扩展到 Cloud TPU。

**「方案」** 该后端以外置插件形式接入 vllm-torchtpu-core，为注意力计算、Pallas 内核和分布式执行提供 TPU 专用层，使现有扩散引擎、调度器和兼容 OpenAI 的 API 无需修改即可运行；首版已在 TPU v7x 上验证 FLUX、Qwen-Image、Wan 和 LTX-2 系列的图像或视频生成。默认使用 Pallas flash attention，并为 Wan 提供融合 QK 归一化与旋转位置编码的内核；模型默认以 eager 模式运行，FLUX、Qwen-Image 和 Wan 可选择通过 torch.compile 编译。单台主机最多支持 8 个 v7x 设备，可通过张量、CFG 和序列并行拆分工作；多主机服务尚不支持。作者称，每次拉取请求和每夜任务都会在 TPU 上测试，并以 diffusers 的参考结果验证输出；不同模型覆盖的测试范围有所区别。新分辨率、帧数或步数的首次请求会触发编译，因此测量延迟前需要预热；文章未给出性能数据。

**「启示」** 作者将首版定位为在不改动上层服务栈的情况下支持 TPU 扩散推理的基础，后续仍需补齐多主机、更广泛的模型与编译支持等能力。

**标签**: `#Cloud TPU`, `#vLLM-Omni`, `#diffusion serving`, `#parallel inference`, `#Pallas kernels`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

据路透社报道，蚂蚁集团孵化的人工智能公司 RobbyAnt 宣布完成 60 亿元人民币 A 轮融资。公司称，资金将主要用于开发帮助机器人理解环境并行动的基础模型，加快商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 成立于 2024 年 12 月，专注于为机器人打造通用智能；具身智能旨在让机器人感知环境并与物理世界互动。

**标签**: `#RobbyAnt`, `#A轮融资`, `#具身智能`, `#蚂蚁集团`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门印发规划，提出到 2030 年基本建成现代化城市基础设施体系，并建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 城市地下管网承担供水、供热、燃气输送和排水等基本服务，是城市运行的重要基础设施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.haiwainet.cn/n/2026/0701/c3541093-32964197.html">news.haiwainet.cn/n/2026/0701/c3541093-32964197.html</a></li>

</ul>
</details>

**标签**: `#中国经济`, `#基础设施`, `#十五五规划`, `#城市地下管网`, `#公共政策`

---