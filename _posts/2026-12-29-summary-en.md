---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 32 items, 12 important content pieces were selected

---

**Technology News**
1. [Report Claims Decades-Old glibc Bug Enables Local Root Access](#item-tech-news-1) ⭐️ 8.0/10
2. [GitHub repository raises questions about Langlands reciprocity claims](#item-tech-news-2) ⭐️ 7.0/10
3. [Google Reports Model Code Theft From Testing Environment](#item-tech-news-3) ⭐️ 7.0/10
4. [Moore Threads Announces KUAE 3.0 100,000-GPU Cluster](#item-tech-news-4) ⭐️ 7.0/10
5. [Telegram Releases TinyASR for Speech Recognition in 75 Languages](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX Reportedly Seeks FCC Approval for 605-Satellite Lunarlink Network](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Running MAGI-2 on vLLM-Omni](#item-tech-blog-1) ⭐️ 8.0/10
2. [Full-Duplex Tool Calling in vLLM-Omni](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime 0.4.0: Faster and More Reliable RL Training](#item-tech-blog-3) ⭐️ 7.0/10
4. [Cloud TPU Backend for vLLM-Omni](#item-tech-blog-4) ⭐️ 5.0/10

**Financial News**
1. [RobbyAnt raises 6 billion yuan in Series A funding](#item-finance-news-1) ⭐️ 7.0/10
2. [China sets urban infrastructure targets](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Report Claims Decades-Old glibc Bug Enables Local Root Access](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A report claims that a 26-year-old glibc bug can allow local privilege escalation to root without a password. The supplied material does not establish affected versions, exploitation prerequisites, or whether a fix is available.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** glibc is the GNU C library used by many Linux programs for basic operations, including environment-variable handling and character encoding. A setuid program can run with its owner’s privileges rather than those of the user who starts it, so it must handle user-controlled input carefully.

**「Community discussion」** One commenter attributed the problem to a combination of environment-variable filtering and character-encoding string handling, including a change in how NUL bytes affect string length. Another advocated limiting character encoding to UTF-8.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#Linux security`, `#privilege escalation`, `#character encoding`

---

<a id="item-tech-news-2"></a>
### [GitHub repository raises questions about Langlands reciprocity claims](https://github.com/constantterm/gln) ⭐️ 7.0/10

A GitHub repository titled “Langlands reciprocity for GL\_n over number fields and Grand Riemann Hypothesis” has prompted discussion among mathematics readers. The supplied material does not establish whether its claims have been verified or identify its authors.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Background」** The Langlands program seeks connections between number theory and automorphic forms. The Grand Riemann Hypothesis extends the Riemann hypothesis to automorphic L-functions, asserting that all their nontrivial zeros lie on the critical line.

**「Discussion」** One commenter suggested that, if the work holds up, it could settle or affect several open problems, including cases of Langlands reciprocity and modularity. Another speculated about authorship based on similarities in line breaks with an earlier release; that attribution remains unconfirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#mathematics`, `#Langlands program`, `#Riemann hypothesis`, `#open problems`

---

<a id="item-tech-news-3"></a>
### [Google Reports Model Code Theft From Testing Environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

Google reported that an attacker accessed an isolated cloud testing environment between December 24 and 25 and copied code from two widely available models, Gemini 4 Hydrogen and Gemini 4 Carbon, according to the supplied report. The attacker exploited a vulnerability associated with an employee credential, and Google says it has blocked their access. Google says it found no evidence of model tampering, insider involvement, or unauthorized access to customer, user, training or unreleased next-generation model data; it is working with law enforcement.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Model weights are numerical parameters learned during training, while code specifies how a model is implemented and run. Google’s description of the copied “code” does not clarify whether model weights were included.

**「Community discussion」** One commenter questioned whether the reported theft of model code meant model weights were also taken, suggesting the wording was unclear. Their speculation about what was copied is not established by the supplied report.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**Tags**: `#security incidents`, `#AI models`, `#data exfiltration`, `#Google`

---

<a id="item-tech-news-4"></a>
### [Moore Threads Announces KUAE 3.0 100,000-GPU Cluster](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

Moore Threads announced KUAE 3.0, a 100,000-GPU AI computing cluster that it says can train models with more than 10 trillion parameters. The company claims 240 EFLOPS of AI compute, 25 PB of system memory and 350 PB of storage for the liquid-cooled system, along with over 95% operational stability and 185 MW of power consumption. It also introduced a training suite with the KUAE Insight diagnostic tool and SimuMax performance simulator, saying it supports commonly used reinforcement learning frameworks; the source provides no independent verification or deployment details.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Moore Threads describes MTT KUAE as an integrated AI data-center solution built around its MTT S5000 GPUs and training and inference systems. In November 2026, the company released KUAE Training Suite v2.2.0, which it said supported training trillion-parameter models across 10,000 GPUs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mthreads.com/product/KUAE">MTT KUAE | 智算中心全栈解决方案 | 摩尔线程</a></li>
<li><a href="https://developer.mthreads.com/news/98">摩尔线程发布KUAE Training Suite v2.2.0，构建万卡万亿模型工厂训练...</a></li>

</ul>
</details>

**Tags**: `#AI 基础设施`, `#GPU 集群`, `#大模型训练`, `#摩尔线程`

---

<a id="item-tech-news-5"></a>
### [Telegram Releases TinyASR for Speech Recognition in 75 Languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has released TinyASR, an open-source speech recognition library with INT4-quantized Zipformer models covering 75 languages. Each model is about 30–38 MiB and can run on phones, computers and in browsers via WebAssembly; the source says anyone can use it for free in their projects. Founder Pavel Durov claims it is the best on-device speech-to-text model across those languages, but the report provides no benchmark data to substantiate that claim.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** INT4 quantization stores model weights using four-bit integers, reducing their storage requirements compared with higher-precision formats. WebAssembly allows compatible software to run in a browser.

**Tags**: `#语音识别`, `#开源模型`, `#端侧 AI`, `#模型量化`, `#WebAssembly`

---

<a id="item-tech-news-6"></a>
### [SpaceX Reportedly Seeks FCC Approval for 605-Satellite Lunarlink Network](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has reportedly applied to the FCC to deploy Lunarlink, a 605-satellite network intended to serve the lunar surface and spacecraft traveling between Earth and the Moon. The proposal calls for 288 satellites in lunar orbit and 317 in cislunar space, including relays for Starship and other spacecraft. The lunar-orbit constellation would operate at altitudes of 300–1,800 kilometers, with an additional imaging layer below 300 kilometers; the satellites would use optical links, connect to Starlink and support communications via phased-array antennas. The reported application and deployment prospects have not been independently verified.

telegram · zaihuapd · Dec 29, 16:39

**「Background」** Lunar relay satellites can carry communications between Earth and spacecraft or surface equipment when a direct link is unavailable, such as on the Moon’s far side.

**「Impact」** If approved and deployed, Lunarlink could give lunar missions a relay path to Earth through Starlink, including for rover control and crewed spacecraft data. Missions cannot yet rely on the proposed network.

**Tags**: `#SpaceX`, `#卫星通信`, `#月球探索`, `#光学通信`, `#航天硬件`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Running MAGI-2 on vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Sand.ai’s MAGI-2 jointly generates video and stereo audio with a 482-billion-parameter diffusion transformer, making both model memory and attention expensive. A ten-second, 720p clip produces 226,800 video tokens and 431 audio tokens, which the model processes together over 16 denoising steps.

**「Solution」** The authors shard the model’s mixture-of-experts layers by routing head across eight GPUs, exchanging activations before expert selection and after local reduction so communication does not grow with the eight experts selected per head. On eight B300s, switching FlashInfer’s routed experts from BF16 to four-bit NVFP4 reduced peak PyTorch allocation from 173.42 to 89.41 GiB, while single-run generation times were 113.36 and 111.58 seconds; the authors caution against treating that difference as a repeatable speedup. The four-bit output also had greater RGB error against native BF16, and audio quality and lip sync were not scored. To reduce the separate attention cost, Sol-Attn approximates some video-block interactions while keeping audio, text and reference blocks dense; at 93,795 synthetic tokens, its operator was 3.55× faster than dense attention on an RTX PRO 6000, not an end-to-end measurement. Streaming weights from host memory can further reduce GPU residency, but faster attention can leave less time to prefetch: in one four-second H100 test, some copies stalled even as server time fell from 62.16 to 39.81 seconds.

**「Takeaway」** The authors show that supporting a model of this size requires coordinating expert placement, precision, attention and weight movement rather than optimizing any one in isolation. Their measurements also distinguish memory and operator gains from end-to-end speed and output-quality claims.

**Tags**: `#mixture-of-experts`, `#diffusion-model-inference`, `#distributed-inference`, `#quantization`

---

<a id="item-tech-blog-2"></a>
### [Full-Duplex Tool Calling in vLLM-Omni](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** A voice assistant that waits to finish speaking before invoking tools cannot fully respond to a user who continues talking. The author explains that MiniCPM-o 5.5 can listen, speak and request tools concurrently, so clients that check for calls only after receiving audio may miss them.

**「Solution」** For each second of input, the model’s Thinker produces a spoken slot containing text or a Listen decision, followed by a non-spoken slot for reasoning and tool calls; only the spoken slot feeds speech synthesis. Calls can span input units, and once a complete call arrives, the client should validate permissions, execute it asynchronously and return its result using the supplied call ID. Results enter the next eligible input unit, so they can influence later speech but cannot change audio already generated; playback acknowledgements help the server handle interruptions. The author estimates that media embeddings from one 720p frame and one second of audio per second add about 89 MiB of attention-cache data per minute, excluding other tokens and overhead, while routed expert weights alone occupy 60 GiB in BF16. For local serving on two 80 GB H100s, the article calls for a profile that splits the Thinker across GPUs and notes that weights were listed as forthcoming; OpenBMB reports 42.8% Action Pass@1 and 37.0% Task Pass@1 over 100 tool-calling tasks and three runs.

**「Takeaway」** The article’s central point is that full-duplex tool use depends on coordinating independent speech, listening and tool events—not merely adding function calls to a voice interface.

**Tags**: `#full-duplex AI`, `#tool calling`, `#multimodal inference`, `#vLLM-Omni`, `#model serving`

---

<a id="item-tech-blog-3"></a>
### [vime 0.4.0: Faster and More Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Reinforcement learning training alternates between generating samples with a policy and updating it, but centralized scheduling, repeated weight transfers, and disagreements between training and inference can slow or disrupt the loop.

**「Solution」** vime 0.4.0 distributes rollout scheduling across Ray nodes and assembles batches globally, while retaining request state and KV cache across weight updates to avoid recomputing long prefixes. In a GRPO test on 32 NPUs, the authors report that rollout time per step fell from 451.65 to 383.24 seconds and end-to-end throughput rose 19.22% versus a single-worker configuration. Sparse synchronization sends only changed weight values and indices; on Qwen3-30B-A3B it reduced average transfer size from 56.87 to 0.38 GiB and synchronization time from 31.63 to 12.58 seconds, measured over just three updates after initialization. Online speculative decoding trains a smaller draft model as the policy changes; in an eight-GPU test, DSpark cut rollout time by 2.02× but improved the full training step by a smaller 1.21×. For reliability, checksums detect initial weight-transfer mismatches, fixed-context trace replay helps locate probability divergences, and recovery can reuse saved samples and scores. An updated accelerator interface also supports a unified workflow across NVIDIA CUDA, Ascend NPUs, and AMD ROCm.

**「Takeaway」** The release treats RL training performance as a whole-loop problem: faster generation helps most when scheduling, weight synchronization, consistency, and recovery also keep pace. The reported gains are workload-specific, and the sparse-transfer measurements remain a short initial sample.

**Tags**: `#reinforcement learning`, `#distributed training`, `#speculative decoding`, `#weight synchronization`, `#fault tolerance`

---

<a id="item-tech-blog-4"></a>
### [Cloud TPU Backend for vLLM-Omni](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM serving to models that generate images, video, audio, and text, but its diffusion pipelines needed a TPU-specific backend to run on Google Cloud TPU. The authors introduce vllm-omni-torchtpu 0.34.0 as a foundation for that support, initially on TPU v7x \(Ironwood\).

**「Solution」** The backend is an automatically detected plugin that supplies TPU attention, kernels, and distributed setup while leaving vLLM-Omni’s engine, schedulers, model code, and OpenAI-compatible API server unchanged. It validates diffusion models from the FLUX, Qwen-Image, Wan, and LTX-2 families, using Pallas flash attention by default and a fused normalization and positional-encoding kernel for Wan. Models run eagerly by default; optional torch.compile support covers FLUX, Qwen-Image, and Wan, while LTX-2 compilation remains planned, and a new resolution, frame count, or step count incurs first-request compilation. Parallel execution can split weights, guidance passes, or sequences across up to eight devices on one host; multi-host serving is not yet supported. The authors report pull-request and nightly TPU tests against Diffusers reference outputs, but provide no performance measurements.

**「Takeaway」** The authors present the release as a way to reuse vLLM-Omni’s serving stack on TPU through a hardware-specific plugin, while broader model coverage and multi-host scaling remain future work.

**Tags**: `#Cloud TPU`, `#vLLM-Omni`, `#diffusion serving`, `#parallel inference`, `#Pallas kernels`

---

## Financial News

<a id="item-finance-news-1"></a>
### [RobbyAnt raises 6 billion yuan in Series A funding](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

RobbyAnt, an AI company incubated by Ant Group, said it raised 6 billion yuan in a Series A funding round. The company said it would use the money to develop AI models for robots and accelerate their commercial deployment.

telegram · zaihuapd · Dec 29, 05:18

**「Background」** Founded in December 2024, RobbyAnt develops general-purpose AI for robots, an area known as embodied AI.

**Tags**: `#RobbyAnt`, `#A轮融资`, `#具身智能`, `#蚂蚁集团`

---

<a id="item-finance-news-2"></a>
### [China sets urban infrastructure targets](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese government departments issued an urban infrastructure plan targeting a largely modernized system by 2030 and calling for 770,000 kilometers of underground pipelines to be built or upgraded.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The plan also covers transport and parking facilities, as well as safety improvements to roads and bridges.

**Tags**: `#中国经济`, `#基础设施`, `#十五五规划`, `#城市地下管网`, `#公共政策`

---