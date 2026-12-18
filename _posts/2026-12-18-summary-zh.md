---
layout: default
title: "Horizon Summary: 2026-12-18 (ZH)"
date: 2026-12-18
lang: zh
---

> 从 48 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [Google 发布 Gemini Helium，面向高吞吐量任务](#item-tech-news-1) ⭐️ 8.0/10
2. [Meta Muse Glimmer 1.5 30B 模型](#item-tech-news-2) ⭐️ 7.0/10
3. [GPT-Live-1.2 支持全双工实时视频](#item-tech-news-3) ⭐️ 7.0/10
4. [Swarmholler 支持离线搜索图书和论文目录](#item-tech-news-4) ⭐️ 7.0/10
5. [chonk.cpp 作者称单张 RTX 3090 达到 107.9 tok/s](#item-tech-news-5) ⭐️ 7.0/10
6. [Google 推出 LiteRT 加速器以加快桌面运行 Gemma 4](#item-tech-news-6) ⭐️ 7.0/10
7. [Contabo 遭遇未授权访问，影响范围尚不明确](#item-tech-news-7) ⭐️ 7.0/10
8. [报道称英国税务机构未通知 850 万数据被盗者](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 开源 Rust 风格语言 Rattle](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM Ascend 的异步专家负载均衡](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [纽约联储主席称人工智能需求可能推高利率](#item-finance-news-1) ⭐️ 7.0/10
2. [华为规划 2027 年出货超 200 万颗 AI 芯片](#item-finance-news-2) ⭐️ 7.0/10
3. [英伟达要求云服务商核查下游客户](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Google 发布 Gemini Helium，面向高吞吐量任务](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google 发布 Gemini Helium，面向高吞吐量、并行子智能体和复杂多步骤任务，支持 100 万 token 的上下文窗口。Google 称，在默认思考设置下，Helium 达到 Hydrogen 的最高智能水平，同时输出 token 减少逾 40%；在内部实时编程测试中，中等思考模式的成本预计降低 20% 至 30%，这些优势尚无独立基准验证。模型定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，即日起通过 Gemini API、Google AI Studio、Google Antigravity、面向企业的 Gemini 和 Gemini 应用等渠道开放，也向 Google AI Pro 与 Ultra 订阅用户开放。

telegram · zaihuapd · 12月18日 15:49

**「背景」** 作为此次比较对象，Gemini 4 Hydrogen 的定价同样为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元。因此，Google 宣称的 Helium 成本优势并非来自更低的每 token 标价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/">Introducing Gemini 4 Hydrogen for Agentic Workflows</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#大语言模型`, `#AI 智能体`, `#模型推理成本`

---

<a id="item-tech-news-2"></a>
### [Meta Muse Glimmer 1.5 30B 模型](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta 的 Muse Glimmer 1.5 30B 模型已有 Hugging Face 页面，供关注模型推理和编程能力的开发者查看。现有资料不足以核实其基准成绩、上下文长度或具体硬件要求。

hackernews · giancarlostoro · 12月18日 21:24 · [社区讨论](https://news.ycombinator.com/item?id=50957517)

**「背景」** 模型名称中的 30B 表示约 300 亿个参数。部署时，保存模型权重所需的内存取决于数值精度或量化方式。

**「社区讨论」** 一位评论者认为该模型的基准表现与 Mistral 5 Nano 接近，但由于两者架构不同，同一硬件上的推理速度可能有差异。另一位评论者期待其编程能力，同时指出基准成绩仍需经真实使用检验。

**标签**: `#large language models`, `#open-weight models`, `#AI coding`, `#model inference`

---

<a id="item-tech-news-3"></a>
### [GPT-Live-1.2 支持全双工实时视频](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI 发布语音模型 GPT-Live-1.2，ChatGPT 可同时听、说、看，支持摄像头实时视频和手机屏幕共享。Plus、Pro、Business 和 Enterprise 用户默认使用该模型，Free 和 Go 用户默认使用 GPT-Live-1.2 Quip；视频和屏幕共享功能在 iOS 和 Android 上提供。开发者也可通过 API 使用该模型及视频功能。ChatGPT 还新增 15 种语音，总数达到 41 种。

hackernews · ilkkao · 12月18日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50953208)

**「背景」** 实时多模态交互让模型结合用户提供的画面和语音理解问题。此处的全双工视频指模型观看共享画面的同时聆听并回应，不意味着它一定会生成视频画面。

**「社区讨论」** 一位开发者称，他将 GPT-Live-1.2 接入自建的 PS5 游戏助手，让助手接收视频流并回答游戏过程中的问题。另一位长期测试 OpenAI 音频模型的用户则认为，近期模型的对话体验不如早期版本自然；这些都是个人体验，并非独立测试结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT‑Live‑1.2 with full-duplex video - OpenAI</a></li>

</ul>
</details>

**标签**: `#multimodal AI`, `#real-time AI`, `#video processing`, `#OpenAI`

---

<a id="item-tech-news-4"></a>
### [Swarmholler 支持离线搜索图书和论文目录](https://github.com/emberian/swarmholler) ⭐️ 7.0/10

开源工具 Swarmholler 可利用 Anna’s Archive 数据库转储及其他目录构建本地 SQLite 索引，让用户通过浏览器或终端离线搜索图书和论文。选定文件后，它可以查找对应的种子、获取所需分块，并用目录中的哈希值校验结果。对于有 DOI 的论文，它还可以通过 OpenAlex 查找开放获取的 PDF。

hackernews · rendx · 12月18日 18:04 · [社区讨论](https://news.ycombinator.com/item?id=50954980)

**「背景」** BitTorrent 将文件分成数据块，由网络中的节点传输；目录中的哈希值可用于核对取得的文件。DOI 是用于标识论文等学术内容的持久标识符。

**「社区讨论」** 一位评论者指出，不同馆藏的目录存在重叠，并询问搜索结果是否会按 ISBN 合并，还是保留各个版本以便用户选择有做种者的副本。现有讨论未给出答案。

**标签**: `#open-source`, `#offline-search`, `#sqlite`, `#torrent`, `#scholarly-publications`

---

<a id="item-tech-news-5"></a>
### [chonk.cpp 作者称单张 RTX 3090 达到 107.9 tok/s](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

chonk.cpp 作者报告称，在单张 RTX 3090 上运行 95B 参数的 Mistral 5 Nano 时达到 107.9 tok/s，但未在所给材料中说明该成绩的测试条件。作者还称，v1.1 在 32K 上下文测试中将预填充速度从 412.51 提升至 1,625.37 tok/s，解码速度从 67.63 提升至 79.33 tok/s；两次测试均使用 Q8\_0 和 MTP-2。32K 测试的提示词重复了段落和 Python 函数，因此不能据此推断真实工作负载下的性能。

hackernews · V3sr · 12月18日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50956530)

**「背景」** 混合专家模型（MoE）在处理每个 token 时只激活部分专家，而非全部参数。chonk.cpp 是基于 llama.cpp 的补丁，使用系统内存存放专家权重，并利用 GPU 缓存等机制运行模型。

**「社区讨论」** 一位用户报告称在 RTX 4090 上运行时获得约 70 tok/s，但尚需进一步调整。另一位使用 24GB 显存运行量化模型的用户询问 Mistral 5 Nano 的实际使用体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.technology-times.com/posts/20261218-show-hn--107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano--95b---chonk-cpp-f6de8fae77/">Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B ...</a></li>
<li><a href="https://daily.dev/posts/show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b-chonk-cpp--ly4dej435">Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano...</a></li>

</ul>
</details>

**标签**: `#llm-inference`, `#consumer-gpus`, `#quantization`, `#inference-performance`

---

<a id="item-tech-news-6"></a>
### [Google 推出 LiteRT 加速器以加快桌面运行 Gemma 4](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google 宣布新的 LiteRT 加速器，旨在加快 Gemma 4 在桌面设备上的运行速度。评论者引用的一项基准测试称，在搭载 M4 Pro 的 MacBook Pro 上使用 Apple Neural Engine 运行 Gemma 4 E2B 进行文档摘要，比 LiteRT 的 GPU 方案快 1.5 倍、能耗低 13.2 倍；该结果仅针对特定模型、设备和任务。

hackernews · xnx · 12月18日 14:57 · [社区讨论](https://news.ycombinator.com/item?id=50952346)

**「背景」** Google 此前已介绍如何借助 LiteRT-LM 在笔记本电脑上本地运行 Gemma 4 12B，并提供了性能和内存基准。

**「社区讨论」** 评论者 herf 指出，该摘要测试更侧重处理输入的预填充阶段，不能代表生成阶段的性能；他还提出，可以探索用 NPU 处理输入、用 GPU 生成文本，但这只是设想。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.googleblog.com/bringing-gemma-4-12b-to-your-laptop-unlocking-local-agentic-workflows-with-google-ai-edge/">Bringing Gemma 4 12B to your Laptop: Unlocking Local, Agentic ...</a></li>

</ul>
</details>

**标签**: `#LiteRT`, `#Gemma`, `#Local AI`, `#Hardware Acceleration`

---

<a id="item-tech-news-7"></a>
### [Contabo 遭遇未授权访问，影响范围尚不明确](https://chalmovsky.com/posts/contabo) ⭐️ 7.0/10

据报道，VPS 服务商 Contabo 检测到其系统遭到未授权访问。现有信息尚未说明事件涉及哪些系统、数据或客户，也无法确定影响范围。

hackernews · chalmovsky · 12月18日 14:10 · [社区讨论](https://news.ycombinator.com/item?id=50951711)

**「背景」** Contabo 提供虚拟专用服务器（VPS）等托管服务。此前，Contabo 表示于 2026 年 11 月 14 日发现系统遭未经授权的访问；据安全媒体报道，公司阻断了访问，并请外部专家开展取证调查。

**「对客户的影响」** 一篇第三方事件分析称，Contabo 已重置所有 VNC 密码。使用 VNC 远程管理 VPS 的客户应检查访问是否正常，并确认重置后的凭据。

**「社区讨论」** 一名评论者反驳了 Contabo 连续 33 天没有沟通的说法，称自己在 2026 年 11 月 17 日收到过通知邮件。该评论者引用的邮件称，Contabo 于 11 月 14 日发现未授权访问，访问已被阻止，事件范围和影响仍在调查中；这一说法尚未得到独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.contabo.com/en/support/solutions/articles/103000426255-potential-security-incident-of-14-november-2026-resolved-">Potential security incident of 14 November 2026 [Resolved]</a></li>
<li><a href="https://www.secure.com/news/contabo-security-incident">Contabo Security Incident: All VNC Passwords Reset</a></li>
<li><a href="https://foisal.org/blog/contabo-security-incident-november-2026">Contabo Security Incident (November 2026): What VPS Users ...</a></li>

</ul>
</details>

**标签**: `#security incident`, `#VPS hosting`, `#cloud infrastructure`, `#incident response`

---

<a id="item-tech-news-8"></a>
### [报道称英国税务机构未通知 850 万数据被盗者](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

据报道，英国税务机构遭到黑客攻击，850 万人的数据被盗，但机构没有通知这些人。现有材料未提供漏洞细节或被盗数据的完整范围。

hackernews · dp-hackernews · 12月18日 18:20 · [社区讨论](https://news.ycombinator.com/item?id=50955223)

**「事件背景」** 据 The Record 报道，英国税务海关总署（HMRC）此前已知其一台服务器存在一个近六年的漏洞，但决定不予修复。约五个月后，攻击者利用该漏洞入侵。

**「社区讨论」** 有评论者质疑将来电者姓名、地址及联系时间视为低敏感度信息，认为这些信息可能被用于冒充英国税务海关总署（HMRC）行骗。这是评论者对潜在风险的判断，而非已证实的滥用情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://therecord.media/british-tax-agency-hacked-and-never-told-victims">British tax agency was hacked and never told 8.5 million ...</a></li>

</ul>
</details>

**标签**: `#data-breach`, `#cybersecurity`, `#government`, `#privacy`

---

<a id="item-tech-news-9"></a>
### [Anthropic 开源 Rust 风格语言 Rattle](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic 在 GitHub 开源了 Rust 风格的依赖类型语言 Rattle，作为研究预览版提供，代码采用 Apache 2.0 许可证。项目旨在实现端到端验证，直至目标处理器运行的可执行字节；其构建性能目标是调试构建比 Rust 快 10 倍，增量模式下从修改到生成二进制耗时不到 100 毫秒，但目前没有提供实测依据。

telegram · zaihuapd · 12月18日 16:29

**「背景」** 依赖类型允许类型包含具体的值，从而让开发者将部分程序性质表达为类型并进行形式化验证。验证最终的可执行字节，则将检查范围扩展到源代码之外，涉及编译后实际运行的机器码。

**「使用限制」** Rattle 目前不维护，也不接受外部贡献，开发者评估使用时需要考虑这一限制。

**标签**: `#Rattle`, `#编程语言`, `#形式化验证`, `#构建性能`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM Ascend 的异步专家负载均衡](https://vllm.ai/blog/2026-12-18-vllm-ascend-eplb) ⭐️ 8.0/10

rss · vLLM Blog · 12月18日 00:00

**「背景」** MoE 模型将专家分布到多块 NPU 后，热门专家的负载可能集中在少数设备；由于各层需要同步，最慢设备会拖慢整体推理。复制热门专家可以分散负载，但在线调整还须避免频繁迁移、权重传输阻塞和静态计算图失效。

**「方案」** vLLM Ascend 复用上游 EPLB 控制机制，由默认策略 STAIR 根据负载均值、波动和专家共同激活情况规划布局，并用阈值、回退检查及迁移预算限制抖动和跨节点传输。后台通过 HIXL 从远端 NPU 读取原生格式权重到接收缓冲区，主线程仅在推理步骤之间逐层提交并更新路由，避免读取未写完的权重；若 HIXL 不可用则回退到 torch\_gloo。固定形状的路由表原位更新以兼容静态图重放，门控与专家映射融合则减少额外内核启动。在单节点 8×A5、DeepSeek-V4.1-Flash 的测试中，相比关闭 EPLB，总吞吐从 9,784.3 升至 10,514.6 tok/s，平均输出 token 时间从 105.6 降至 97.3 ms；但单次工作负载和较低的尾延迟不足以证明迁移完全没有造成停顿。

**「启示」** 作者的核心观点是，在线专家负载均衡不仅需要合理复制热点，还需要让迁移、权重布局和推理图共同适配，才能在服务中发挥作用。当前实测范围有限，且 A2 不支持冗余专家。

**标签**: `#mixture-of-experts`, `#load-balancing`, `#inference-serving`, `#npu`, `#asynchronous-data-transfer`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [纽约联储主席称人工智能需求可能推高利率](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

纽约联储主席约翰·威廉姆斯表示，人工智能相关投资和支出正在推高价格，未来几年可能带来更多通胀压力，需要适度提高利率；但他仍预计通胀会逐渐回落。

rss · CNBC Finance · 12月18日 19:54

**「背景」** 一周多前，美联储决策委员会一致同意将基准利率上调 0.25 个百分点，这是自 9 月以来第二次加息。

**标签**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#artificial intelligence`

---

<a id="item-finance-news-2"></a>
### [华为规划 2027 年出货超 200 万颗 AI 芯片](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

据路透社援引知情人士报道，华为向供应商提出 2027 年出货超过 200 万颗 AI 芯片的目标，约为 2026 年的两倍；但配套高速内存短缺可能影响目标实现。

telegram · zaihuapd · 12月18日 10:37

**「背景」** 华为轮值董事长徐直军此前称，升腾芯片 2026 年出货量已超过 100 万颗；高带宽内存是 AI 芯片配套使用的高速内存。

**「影响」** 知情人士称，华为已要求部分客户自备高速内存，并警告部分产品可能改用较旧的内存。

**标签**: `#华为`, `#AI芯片`, `#高带宽内存`, `#半导体供应链`

---

<a id="item-finance-news-3"></a>
### [英伟达要求云服务商核查下游客户](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

据报道，英伟达要求租用其芯片的云服务商核查直接客户之外的算力使用方、应要求提供记录，并上报疑似出口管制违规。相关文件是在美国限制中国企业远程访问先进 AI 芯片的规则于 11 月 19 日生效后提供的。

telegram · zaihuapd · 12月18日 14:24

**「背景」** 此前，美国于 11 月 19 日实施规则，限制中国企业远程使用先进人工智能芯片。

**标签**: `#英伟达`, `#出口管制`, `#人工智能芯片`, `#云计算`

---