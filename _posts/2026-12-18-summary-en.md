---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 48 items, 13 important content pieces were selected

---

**Technology News**
1. [Google launches Gemini Helium for high-throughput tasks](#item-tech-news-1) ⭐️ 8.0/10
2. [Meta’s Muse Glimmer 1.5 Appears as a 30B Model](#item-tech-news-2) ⭐️ 7.0/10
3. [GPT-Live-1.2 Adds Full-Duplex Video to ChatGPT](#item-tech-news-3) ⭐️ 7.0/10
4. [Swarmholler Brings Offline Search to Book and Paper Catalogs](#item-tech-news-4) ⭐️ 7.0/10
5. [chonk.cpp reports faster Mistral 5 Nano inference on RTX 3090](#item-tech-news-5) ⭐️ 7.0/10
6. [Google Announces LiteRT Accelerators for Desktop Gemma 4](#item-tech-news-6) ⭐️ 7.0/10
7. [Contabo Investigates Unauthorized Access](#item-tech-news-7) ⭐️ 7.0/10
8. [HMRC reportedly did not notify 8.5 million people after data theft](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic Open-Sources Rattle as a Research Preview](#item-tech-news-9) ⭐️ 7.0/10

**Technology Blog**
1. [Asynchronous Expert Load Balancing in vLLM Ascend](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [Fed’s Williams Sees AI Spending Adding to Inflation](#item-finance-news-1) ⭐️ 7.0/10
2. [Huawei targets over 2 million AI chip shipments in 2027](#item-finance-news-2) ⭐️ 7.0/10
3. [Nvidia asks cloud companies to check downstream customers](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google launches Gemini Helium for high-throughput tasks](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google has launched Gemini Helium for high-throughput workloads, parallel subagents and complex multistep tasks. It supports a 1 million-token context window and costs $1.50 per million input tokens and $7.50 per million output tokens. Google says it is available through the Gemini API, Google AI Studio, Google Antigravity, enterprise Gemini and the Gemini app, including for Google AI Pro and Ultra subscribers. Google claims Helium matches Hydrogen’s highest intelligence level under its default thinking setting while producing over 40% fewer output tokens; its internal live coding tests projected 20–30% lower costs in medium thinking mode.

telegram · zaihuapd · Dec 18, 15:49

**「Background」** Google’s earlier Gemini 4 Hydrogen model has the same listed per-token prices as Helium, so Helium’s claimed savings are not based on lower listed rates.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/">Introducing Gemini 4 Hydrogen for Agentic Workflows</a></li>

</ul>
</details>

**Tags**: `#Gemini`, `#大语言模型`, `#AI 智能体`, `#模型推理成本`

---

<a id="item-tech-news-2"></a>
### [Meta’s Muse Glimmer 1.5 Appears as a 30B Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Muse Glimmer 1.5 is presented as a 30-billion-parameter Meta model, with a linked Hugging Face model page. The supplied material does not establish its benchmark performance, context length, or availability terms.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** A 30B model has approximately 30 billion parameters, the learned values it uses to generate responses. Running it locally requires memory to store those parameters, with the amount depending in part on their numerical precision.

**「Community discussion」** One commenter suggested the dense 30B model could be slower than Mistral 5 Nano on the same hardware, while another hoped its reported coding benchmarks would translate to real-world use. A commenter also noted the apparent absence of an FP8 quantization option, which they said can balance speed, performance, and size.

**Tags**: `#large language models`, `#open-weight models`, `#AI coding`, `#model inference`

---

<a id="item-tech-news-3"></a>
### [GPT-Live-1.2 Adds Full-Duplex Video to ChatGPT](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI announced GPT-Live-1.2, a voice model that can listen, speak and see simultaneously using live camera video or phone screen sharing. Plus, Pro, Business and Enterprise users get the model by default, while Free and Go users default to GPT-Live-1.2 Quip. Video and screen sharing are available in the iOS and Android apps, and developers can use the model and video features through the API. ChatGPT also adds 15 voices, bringing its total to 41.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「Background」** Here, full-duplex video means the model can see a live video feed while listening and responding in real time; it does not imply that the model generates video of its own.

**「Community discussion」** One commenter reported connecting the model to a gaming assistant to provide help from a live video stream. Another said recent OpenAI audio models felt less natural in conversation than earlier versions, while others questioned the product’s intended audience and capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT‑Live‑1.2 with full-duplex video - OpenAI</a></li>

</ul>
</details>

**Tags**: `#multimodal AI`, `#real-time AI`, `#video processing`, `#OpenAI`

---

<a id="item-tech-news-4"></a>
### [Swarmholler Brings Offline Search to Book and Paper Catalogs](https://github.com/emberian/swarmholler) ⭐️ 7.0/10

Swarmholler builds local SQLite indexes from Anna’s Archive database dumps and other book and paper catalogs, making them searchable offline through a browser or terminal. For a selected file, it can identify the containing torrent, fetch the needed pieces, and verify the result against the catalog hash. For papers with a DOI, it can also look for an open-access PDF through OpenAlex.

hackernews · rendx · Dec 18, 18:04 · [Discussion](https://news.ycombinator.com/item?id=50954980)

**「Background」** A catalog index contains searchable records describing works; finding a record offline does not necessarily mean the book or paper itself is stored locally.

**「Community discussion」** One commenter asked how Swarmholler handles duplicate books across overlapping collections, suggesting a trade-off between merging results by ISBN and keeping copies separate so users can choose one with seeders. The supplied discussion did not resolve the question.

**Tags**: `#open-source`, `#offline-search`, `#sqlite`, `#torrent`, `#scholarly-publications`

---

<a id="item-tech-news-5"></a>
### [chonk.cpp reports faster Mistral 5 Nano inference on RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

The author of chonk.cpp reports reaching 107.9 tokens per second with the 95B Mistral 5 Nano model on a single RTX 3090. For v1.1, the author reports that at 32K context, prefill improved from 412.51 to 1,625.37 tokens per second and decode from 67.63 to 79.33 tokens per second, using Q8\_0 and MTP-2. Those 32K results are self-reported and used a repetitive prompt, limiting what they establish about real-world performance.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Background」** Mistral 5 Nano is a mixture-of-experts model, which uses a subset of its expert components for each token; chonk.cpp keeps expert weights in system RAM to run the 95-billion-parameter model with a 24 GB GPU. Prefill processes the input prompt, while decode generates the response tokens.

**「Community discussion」** One commenter reported getting 70 tokens per second on an RTX 4090 and said further tuning was needed. Another asked whether the model’s real-world coding experience justified trying it over smaller models that fit within a 24GB VRAM budget.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.dev/posts/show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b-chonk-cpp--ly4dej435">Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano...</a></li>

</ul>
</details>

**Tags**: `#llm-inference`, `#consumer-gpus`, `#quantization`, `#inference-performance`

---

<a id="item-tech-news-6"></a>
### [Google Announces LiteRT Accelerators for Desktop Gemma 4](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google has announced new LiteRT accelerators for running Gemma 4 faster on desktop computers. A commenter quoted a benchmark claiming that Gemma 4 E2B summarized a document 1.5 times faster and used 13.2 times less energy on a MacBook Pro M4 Pro’s Apple Neural Engine than with LiteRT’s GPU implementation.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**「Background」** LiteRT-LM is Google AI Edge’s framework for deploying generative AI models on devices. Google previously demonstrated Gemma 4 12B running locally on laptops with LiteRT-LM.

**「Community discussion」** One commenter noted that summarizing 16,000 tokens into 128 emphasizes input processing, or prefill, rather than output generation. They questioned how the Neural Engine’s power efficiency would compare during generation and suggested that processing input on the NPU and generating output on the GPU might be possible.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.googleblog.com/en/blazing-fast-on-device-genai-with-litert-lm/">Blazing fast on-device GenAI with LiteRT-LM - Google ...</a></li>
<li><a href="https://developers.googleblog.com/bringing-gemma-4-12b-to-your-laptop-unlocking-local-agentic-workflows-with-google-ai-edge/">Bringing Gemma 4 12B to your Laptop: Unlocking Local, Agentic ...</a></li>

</ul>
</details>

**Tags**: `#LiteRT`, `#Gemma`, `#Local AI`, `#Hardware Acceleration`

---

<a id="item-tech-news-7"></a>
### [Contabo Investigates Unauthorized Access](https://chalmovsky.com/posts/contabo) ⭐️ 7.0/10

VPS provider Contabo reportedly detected unauthorized access to its systems and is investigating the scope and impact. The available information does not establish what data or customer systems were affected.

hackernews · chalmovsky · Dec 18, 14:10 · [Discussion](https://news.ycombinator.com/item?id=50951711)

**「Background」** Contabo detected unauthorized access on November 14, 2026. A subsequent security report said the company stopped the access and brought in external incident-response specialists to investigate.

**「Impact on customers」** VPS customers using VNC may need to update saved credentials: a third-party report says Contabo reset all VNC passwords after the incident.

**「Community discussion」** One commenter disputed a claim that Contabo went 33 days without communicating, saying they received an email on November 17. According to the excerpt they shared, Contabo said it detected the access on November 14 and had stopped it.

<details><summary>References</summary>
<ul>
<li><a href="https://help.contabo.com/en/support/solutions/articles/103000426255-potential-security-incident-of-14-november-2026-resolved-">Potential security incident of 14 November 2026 [Resolved]</a></li>
<li><a href="https://www.secure.com/news/contabo-security-incident">Contabo Security Incident: All VNC Passwords Reset</a></li>
<li><a href="https://foisal.org/blog/contabo-security-incident-november-2026">Contabo Security Incident (November 2026): What VPS Users ...</a></li>

</ul>
</details>

**Tags**: `#security incident`, `#VPS hosting`, `#cloud infrastructure`, `#incident response`

---

<a id="item-tech-news-8"></a>
### [HMRC reportedly did not notify 8.5 million people after data theft](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

A report says attackers stole data belonging to 8.5 million people from Britain’s tax agency, HM Revenue and Customs \(HMRC\), and the agency did not notify those affected. The supplied material does not explain how the breach occurred or establish the full scope of the information stolen.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Background」** The report says HM Revenue and Customs knew about a nearly six-year-old flaw in one of its servers but decided not to fix it. Hackers exploited the flaw five months later.

**「Community discussion」** One commenter argued that callers’ names, addresses and contact times should not be considered low-sensitivity data because scammers could use them to impersonate HMRC.

<details><summary>References</summary>
<ul>
<li><a href="https://therecord.media/british-tax-agency-hacked-and-never-told-victims">British tax agency was hacked and never told 8.5 million ...</a></li>

</ul>
</details>

**Tags**: `#data-breach`, `#cybersecurity`, `#government`, `#privacy`

---

<a id="item-tech-news-9"></a>
### [Anthropic Open-Sources Rattle as a Research Preview](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic has open-sourced Rattle, a Rust-style dependently typed programming language, on GitHub under the Apache 2.0 license. The research preview aims to support end-to-end verification down to executable bytes running on the target processor. Its stated performance goals are debug builds 10 times faster than Rust and incremental builds from edit to binary in under 100 milliseconds; no measurements are provided.

telegram · zaihuapd · Dec 18, 16:29

**「Background」** Dependent types allow types to incorporate values, making it possible to express and check certain program properties in the type system. Formal verification checks a program against specified properties, so its guarantees depend on what those specifications cover.

**「Availability」** Developers can inspect and use the code under its open-source license, but the project is not maintained and does not accept contributions.

**Tags**: `#Rattle`, `#编程语言`, `#形式化验证`, `#构建性能`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Asynchronous Expert Load Balancing in vLLM Ascend](https://vllm.ai/blog/2026-12-18-vllm-ascend-eplb) ⭐️ 8.0/10

rss · vLLM Blog · Dec 18, 00:00

**「Background」** In mixture-of-experts inference, popular experts can overload their host NPUs while others sit idle; synchronization then makes the slowest device delay every rank. Expert parallelism load balancing \(EPLB\) replicates hot experts, but must plan stable placements and move their weights without disrupting inference.

**「Solution」** The author describes STAIR, a placement policy that accounts for load variance and correlated expert activity, uses thresholds to limit churn, and rejects layouts that worsen mean or P95 imbalance. A background worker reads weights directly between NPUs into separate buffers, preserving Ascend’s native weight layout; completed layers are committed between forward steps, so inference does not read partially transferred weights. Routing tables are updated in place to preserve static graph replay, while fused gating and expert mapping reduce hot-path overhead; A2 supports EPLB but not redundant experts. In one benchmark on an eight-A5 node serving DeepSeek-V4.1-Flash at concurrency 64, asynchronous EPLB with eight redundant experts increased total throughput from 9,784.3 to 10,514.6 tokens/s and reduced mean time per output token from 105.6 to 97.3 ms. P99 inter-token latency also fell during 11 committed rearrangement cycles, although this single comparison does not by itself prove migrations caused no stalls.

**「Takeaway」** The author’s central argument is that dynamic expert balancing can fit latency-sensitive serving when placement, weight movement, and graph-compatible routing are designed together. The reported gains are promising but specific to the measured workload and hardware.

**Tags**: `#mixture-of-experts`, `#load-balancing`, `#inference-serving`, `#npu`, `#asynchronous-data-transfer`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed’s Williams Sees AI Spending Adding to Inflation](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

New York Federal Reserve President John Williams said AI-related spending could sustain inflation and require somewhat higher interest rates, though he expects inflation to cool over time.

rss · CNBC Finance · Dec 18, 19:54

**「Background」** The Fed raised its benchmark interest rate by a quarter percentage point earlier in December, its second increase since September.

**Tags**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#artificial intelligence`

---

<a id="item-finance-news-2"></a>
### [Huawei targets over 2 million AI chip shipments in 2027](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Huawei aims to ship more than 2 million AI chips in 2027, roughly twice its 2026 shipments, Reuters reported, citing three people familiar with the plans. The sources said a shortage of high-bandwidth memory, fast memory used with AI chips, could put the target at risk.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** High-bandwidth memory is fast memory used alongside AI chips; Reuters’ sources said Huawei has asked some customers to supply their own.

**「Impact」** Huawei has asked some customers to provide their own high-bandwidth memory and warned that some products may use older memory, the sources said.

**Tags**: `#华为`, `#AI芯片`, `#高带宽内存`, `#半导体供应链`

---

<a id="item-finance-news-3"></a>
### [Nvidia asks cloud companies to check downstream customers](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia has reportedly asked cloud companies leasing its chips to check users beyond their direct customers, report suspected export-control violations and provide vetting records on request. The documents followed a US rule effective November 19 restricting Chinese companies’ remote access to advanced AI chips.

telegram · zaihuapd · Dec 18, 14:24

**「Background」** A U.S. rule restricting Chinese companies’ remote access to advanced AI chips took effect on Nov. 19.

**Tags**: `#英伟达`, `#出口管制`, `#人工智能芯片`, `#云计算`

---