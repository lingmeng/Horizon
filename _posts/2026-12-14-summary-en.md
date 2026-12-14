---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 35 items, 12 important content pieces were selected

---

**Technology News**
1. [HCP Terraform Reportedly Remains Down After Weekend](#item-tech-news-1) ⭐️ 8.0/10
2. [Campaign Urges Congress to Reject ID Checks for Open Models](#item-tech-news-2) ⭐️ 7.0/10
3. [Kryptos Logic code reportedly used in Predator spyware](#item-tech-news-3) ⭐️ 7.0/10
4. [Antigravity CLI issue reports 287 GB of writes for a 25 MB log](#item-tech-news-4) ⭐️ 7.0/10
5. [DeepSeek-V4.1-Flash-1214 listed as model update](#item-tech-news-5) ⭐️ 7.0/10
6. [Microsoft Investigates West Europe Microsoft 365 Service Degradation](#item-tech-news-6) ⭐️ 7.0/10
7. [ByteDance launches Seed3D 3.0 with multi-view input](#item-tech-news-7) ⭐️ 7.0/10
8. [Gemini App Adds Agent With Ongoing Conversations](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI rolls out Skydive computer control for ChatGPT on macOS](#item-tech-news-9) ⭐️ 7.0/10

**Technology Blog**
1. [DeepSeek-V4.1-Flash Decode on Atlas 950](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [China shifts consumption tax on cars and motorcycles to retail](#item-finance-news-1) ⭐️ 8.0/10
2. [Fed’s Musalem Expects More Rate Increases](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [HCP Terraform Reportedly Remains Down After Weekend](https://status.hashicorp.com/) ⭐️ 8.0/10

HashiCorp’s HCP Terraform reportedly remained unavailable after the weekend, affecting teams that use the managed service for infrastructure deployments. A commenter reported that the status page expected restoration by 8 p.m. EST on Monday and mentioned a customer re-enablement step; the supplied material does not independently confirm the plan or whether service was restored.

hackernews · Atreiden · Dec 14, 12:58 · [Discussion](https://news.ycombinator.com/item?id=50889233)

**「Background」** HCP Terraform is HashiCorp’s managed infrastructure deployment service. In a December 9 security bulletin, HashiCorp reported unauthorized access to the HCP Terraform environment and said it had directly notified a small subset of affected customers.

**「Community discussion」** One commenter argued that deployment processes should retain a manual fallback when automation or CI is unavailable. Another raised concerns about reports that some customers could not change configurations needed to move away from the service, though those reports were not verified.

<details><summary>References</summary>
<ul>
<li><a href="https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W">HashiCorp has identified unauthorized access within the HCP ...</a></li>

</ul>
</details>

**Tags**: `#HCP Terraform`, `#service outage`, `#infrastructure as code`, `#deployment resilience`

---

<a id="item-tech-news-2"></a>
### [Campaign Urges Congress to Reject ID Checks for Open Models](https://osaidefense.org/campaigns/stop-the-trace-act/) ⭐️ 7.0/10

An advocacy campaign at osaidefense.org urges people to ask Congress to oppose ID checks for open AI models. The available material does not establish the proposed checks’ full requirements or who would have to implement them.

hackernews · bilsbie · Dec 14, 16:32 · [Discussion](https://news.ycombinator.com/item?id=50892409)

**「Background」** Model weights are the numerical parameters that encode a trained AI model’s behavior. H.R. 11301 defines a model as “derived from” another if it is created by fine-tuning, distilling, merging, quantizing or otherwise modifying the original model’s weights.

**「Discussion」** One commenter argued that ID checks could miss attacks using stolen credentials and other people’s infrastructure. Another said a definition in H.R. 11301 covers models derived through fine-tuning, distillation, merging, quantization or other weight modifications, and expressed concern about its effect on development work.

<details><summary>References</summary>
<ul>
<li><a href="https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/pdf/BILLS-119hr11301ih.pdf">TH D CONGRESS SESSION H. R. 11301 - GovInfo</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#open models`, `#identity verification`, `#model development`

---

<a id="item-tech-news-3"></a>
### [Kryptos Logic code reportedly used in Predator spyware](https://www.lighthousereports.com/investigation/hidden-exploits/) ⭐️ 7.0/10

An investigation reports that US cybersecurity firm Kryptos Logic provided code used by Predator spyware. The supplied account does not specify which software was targeted or how the code was used.

hackernews · bhrlady · Dec 14, 17:30 · [Discussion](https://news.ycombinator.com/item?id=50893491)

**「Background」** Predator is spyware associated with Intellexa, whose operations and technical capabilities Amnesty International has previously investigated. Zero-day exploits target software vulnerabilities before a fix is available and can be used to install spyware.

**「Community discussion」** A commenter pointed to an Amnesty International technical report that they said analyzes exploits supplied by Kryptos Logic to Intellexa.

<details><summary>References</summary>
<ul>
<li><a href="https://securitylab.amnesty.org/latest/2025/12/intellexa-leaks-predator-spyware-operations-exposed/">To Catch a Predator: Leak exposes the internal operations of ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#spyware`, `#zero-day exploits`, `#surveillance`

---

<a id="item-tech-news-4"></a>
### [Antigravity CLI issue reports 287 GB of writes for a 25 MB log](https://github.com/google-antigravity/antigravity-cli/issues/1641) ⭐️ 7.0/10

A GitHub issue reports that Google Antigravity CLI wrote 287 GB in roughly 3.5 hours for a 25 MB background task log. The supplied information does not establish the cause or how widespread the behavior is.

hackernews · paulgdp · Dec 14, 10:40 · [Discussion](https://news.ycombinator.com/item?id=50888073)

**「Background」** Antigravity CLI brings the Antigravity agent harness’s execution and orchestration capabilities to the terminal. Write amplification occurs when more data is written than is ultimately retained, adding to an SSD’s finite write endurance.

**「User reports」** One commenter separately reported that the Antigravity GUI wrote about 25 GB per day on their system and expressed concern about SSD lifespan. Another described SSD wear from a different application; these accounts do not establish that the CLI report reflects a widespread issue.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-antigravity/antigravity-cli/issues">Issues · google-antigravity/antigravity-cli · GitHub</a></li>

</ul>
</details>

**Tags**: `#AI coding tools`, `#disk I/O`, `#SSD wear`, `#software bugs`

---

<a id="item-tech-news-5"></a>
### [DeepSeek-V4.1-Flash-1214 listed as model update](https://api-docs.deepseek.com/zh-cn/updates/) ⭐️ 7.0/10

DeepSeek-V4.1-Flash-1214 is listed as a model update in a post linking to DeepSeek’s updates page. The supplied material does not include release notes, so its capabilities, availability and changes from earlier models cannot be confirmed.

hackernews · dares2573 · Dec 14, 12:40 · [Discussion](https://news.ycombinator.com/item?id=50889013)

**「Background」** DeepSeek previously upgraded V4.1 Flash to the 1017 version, accessible through the \`deepseek-flash\` API model name. At the time, the company said API calls and pricing remained unchanged.

**「Community discussion」** One commenter posted an unverified SWE-sweep score of 13.1% for the model. Another reported getting more tokens for less money using the earlier DeepSeek Flash V4.1 1017 through OpenRouter and Claude Code.

<details><summary>References</summary>
<ul>
<li><a href="https://api-docs.deepseek.com/updates/">Change Log | DeepSeek API Docs</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#large language models`, `#AI coding`, `#model benchmarks`

---

<a id="item-tech-news-6"></a>
### [Microsoft Investigates West Europe Microsoft 365 Service Degradation](https://status.cloud.microsoft/#2026-12-14) ⭐️ 7.0/10

Microsoft is investigating a network-level issue in West Europe affecting multiple Microsoft 365 services. Most reports have come from Europe, but the scope and root cause remain under investigation; Microsoft says it is reviewing diagnostics and possible failover options.

hackernews · rmedaer · Dec 14, 15:21 · [Discussion](https://news.ycombinator.com/item?id=50891222)

**「Background」** Microsoft 365 is a cloud subscription suite that includes Outlook, Teams and OneDrive. Failover generally involves shifting traffic or services to alternative infrastructure when the primary route is impaired.

**「Community reports」** One commenter reported roughly 40% error rates for 50 minutes on West Europe endpoints, while equivalent workloads in North Europe were unaffected. Another reported Azure Front Door 5xx errors for EMEA clients; a connection to the Microsoft 365 incident has not been established.

<details><summary>References</summary>
<ul>
<li><a href="https://downdetector.com/status/microsoft-365/">Microsoft 365 down? Current problems and outages | US</a></li>

</ul>
</details>

**Tags**: `#Microsoft 365`, `#service outage`, `#cloud networking`, `#incident response`

---

<a id="item-tech-news-7"></a>
### [ByteDance launches Seed3D 3.0 with multi-view input](https://seed.bytedance.com/zh/seed3d_3_0) ⭐️ 7.0/10

ByteDance has launched Seed3D 3.0, a 3D generation model that it says supports geometry resolution up to 4K and texture resolution up to 8K. The model accepts one to six reference images from different viewpoints and supports component separation, completion of occluded areas, and refinement of individual parts while preserving their positions. ByteDance says its Medium setting matches Seed3D 2.0’s geometry generation quality; Seed3D 3.0 is available in Jimeng, with an API planned for Volcano Engine.

telegram · zaihuapd · Dec 14, 12:34

**「Background」** In a 3D model, geometry describes an object’s shape, while textures define its surface appearance. Multiple reference views can show surfaces that are hidden in a single image, though unseen areas must still be inferred.

**Tags**: `#3D生成`, `#生成式AI`, `#Seed3D`, `#多视角重建`, `#字节跳动`

---

<a id="item-tech-news-8"></a>
### [Gemini App Adds Agent With Ongoing Conversations](https://9to5google.com/2026/12/14/gemini-app-agent/) ⭐️ 7.0/10

Google is rolling out Gemini agent for free in Australia, Canada, South Korea and the United States, with plans to reach more countries in early 2027. Available through a new Agent tab on the web, Android, iOS, macOS and Windows, it can continue conversation threads, send proactive messages, handle tasks and work with Gemini Live. The agent can use Google apps including Gmail, Calendar and Drive; in the US, it can also browse the web, make phone calls and shop through Google Pay. Key actions such as sending messages or completing purchases require user approval by tap or voice.

telegram · zaihuapd · Dec 14, 17:26

**「Background」** An AI agent can use tools and services to carry out tasks on a user’s behalf, rather than just generate answers. Gemini Live is Google’s voice-conversation mode for its assistant.

**Tags**: `#Gemini`, `#AI 智能体`, `#谷歌`, `#应用集成`

---

<a id="item-tech-news-9"></a>
### [OpenAI rolls out Skydive computer control for ChatGPT on macOS](https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use) ⭐️ 7.0/10

OpenAI is rolling out Skydive, a ChatGPT macOS upgrade that can click through apps, edit files and work in a browser. OpenAI claims it can control a computer up to 17 times faster than its previous capability; on the OSWorld 2.1 benchmark, it reportedly completed tasks in about 2 minutes, compared with 11 minutes for the older approach. Skydive uses GPT-6.1 Terra to process live screen video and voice, and is rolling out to Pro users outside the European Economic Area, Switzerland and the UK, as well as business premium users.

telegram · zaihuapd · Dec 14, 19:11

**「Background」** Computer-use agents operate applications through a computer’s graphical interface on a user’s behalf. OSWorld 2.1 is a benchmark for evaluating computer-use performance across desktop applications.

**「Permissions and privacy」** Skydive displays on-screen text, drawings and annotations, and asks permission before actions such as sending messages or permanently deleting files. OpenAI says captured images, video and audio are not stored or retained, though interaction transcripts or action logs may be saved if safety systems flag a risk.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/openai-skydive-chatgpt-desktop-control">ChatGPT can now control PCs independently at the speed of thought</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#computer use`, `#ChatGPT`, `#macOS`, `#AI benchmarks`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [DeepSeek-V4.1-Flash Decode on Atlas 950](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · Dec 14, 00:00

**「Background」** The Ascend team evaluated how vLLM Ascend serves DeepSeek-V4.1-Flash on 64 NPUs, where distributing mixture-of-experts \(MoE\) computation can reduce per-device work but introduces communication and synchronization costs.

**「Solution」** At 32 requests per NPU, widening expert parallelism from 8 to 64 increased output from 3,409.63 to 6,604.65 tokens/s/NPU and reduced the mean decode step from 30.13 to 15.80 ms, as each NPU hosted fewer experts. The comparison is not solely an effect of parallelism: EP8 offloaded Engram to CPU, while EP16–64 kept it in NPU memory; gains also diminished at EP64 as other model stages came to dominate. The team reduced host overhead by sharing and batching attention metadata, overlapping preparation with model execution, and pinning rank threads to local CPU pools to limit submission jitter. Its MegaMoE path uses four-bit weights and activations for routed experts, fuses activation processing and requantization, and returns expert outputs through direct remote-memory writes overlapped with computation. At equal input sizes, that kernel achieved 1.065–1.276× the speed of the W4A8 baseline across the reported batches. These are steady-state decode measurements using mock KV cache, synthetic draft-token acceptance and, for the scaling sweep, forced balanced routing; they do not establish real-workload performance or quantization accuracy.

**「Takeaway」** The results illustrate how wider expert parallelism can improve decode throughput when communication, kernels and host scheduling are optimized together, while exposing diminishing returns as the bottleneck shifts to the rest of the model.

**Tags**: `#LLM inference`, `#expert parallelism`, `#performance benchmarking`, `#quantization`, `#vLLM Ascend`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China shifts consumption tax on cars and motorcycles to retail](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 8.0/10

From January 1, 2027, China will collect consumption tax on cars, motorcycles, yachts, other precious jewelry and gemstones at retail rather than at production or import, three government agencies announced. Fireworks will be taxed at 10% at production or import and 5% at wholesale, with the combined rate remaining 15%.

telegram · zaihuapd · Dec 14, 09:34

**「Background」** Revenue from consumption taxes on the five affected product categories will initially remain with the central government; officials will consider transferring it to local governments once the changes are running smoothly.

**Tags**: `#消费税`, `#税收政策`, `#汽车行业`, `#财政收入`

---

<a id="item-finance-news-2"></a>
### [Fed’s Musalem Expects More Rate Increases](https://www.cnbc.com/2026/12/14/fed-alberto-musalem-interest-rate-hikes-inflation.html) ⭐️ 7.0/10

St. Louis Fed President Alberto Musalem said he expects a few more interest rate increases will be needed to bring inflation back toward the Federal Reserve’s 2% target.

rss · CNBC Finance · Dec 14, 14:31

**「Background」** The Fed raised its key rate by a quarter percentage point less than a week earlier; Musalem participates in policy meetings but is not a voting member this year.

**Tags**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#monetary policy`

---