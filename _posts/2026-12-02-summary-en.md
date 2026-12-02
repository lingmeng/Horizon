---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 42 items, 19 important content pieces were selected

---

**Technology News**
1. [NSA urges immediate move to post‑quantum cryptography](#item-tech-news-1) ⭐️ 8.0/10
2. [The Bitter Lesson Ate Your AI Factory](#item-tech-news-2) ⭐️ 8.0/10
3. [ty 1.0: fast Python type checker](#item-tech-news-3) ⭐️ 8.0/10
4. [Amazon launches Ergo, 1.1T‑parameter open‑weight model](#item-tech-news-4) ⭐️ 8.0/10
5. [Tencent, Alibaba, ByteDance shift Nvidia budgets to domestic chips](#item-tech-news-5) ⭐️ 8.0/10
6. [Microsoft: November Outlook outage may cost ~$500M](#item-tech-news-6) ⭐️ 8.0/10
7. [TinyGo 0.45.0 released](#item-tech-news-7) ⭐️ 7.0/10
8. [CellGemma: DeepMind model for cancer therapy discovery](#item-tech-news-8) ⭐️ 7.0/10
9. [Code-driven AI illustrations beat text-to-image for editable assets](#item-tech-news-9) ⭐️ 7.0/10
10. [ATProto Spaces public beta](#item-tech-news-10) ⭐️ 7.0/10
11. [Datasette adds browser-streamed large CSV imports](#item-tech-news-11) ⭐️ 7.0/10
12. [House GOP publishes five takeaways from Jensen Huang testimony](#item-tech-news-12) ⭐️ 7.0/10
13. [CAS Aerospace Institute reports 1 Tbps satellite-to-ground laser link](#item-tech-news-13) ⭐️ 7.0/10
14. [Xiaomi-Robotics-U1: embodied multi-view generation and editing model](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [Warren Buffett dies at 96](#item-finance-news-1) ⭐️ 10.0/10
2. [China to require export licences for large humanoid robots from Dec. 29](#item-finance-news-2) ⭐️ 8.0/10
3. [US population could fall in 2026 for first time since 1790](#item-finance-news-3) ⭐️ 8.0/10
4. [Jensen Huang&\#x27;s return spotlights talent, not just chips, in the U.S.-China AI race](#item-finance-news-4) ⭐️ 7.0/10
5. [France Senate backs €5 daily fee for prisoners \(pending budget\)](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA urges immediate move to post‑quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The U.S. National Security Agency issued a press release advising an immediate transition to post‑quantum cryptography \(PQC\) for national and critical systems, urging industry and government to prioritise migration work. The announcement is an operational advisory calling for accelerated deployment and planning, not a technical claim that currently deployed public‑key algorithms have already been broken. Community reporting of the release indicates the agency’s rationale centers on the risk that adversaries could collect encrypted data now for decryption later as quantum or other advanced capabilities mature.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「What post‑quantum cryptography means」** Post‑quantum cryptography \(PQC\) refers to algorithms designed to remain secure against attacks by quantum computers, and agencies and standards bodies have been working on guidance and migrations for those quantum‑resistant algorithms. The NSA&\#x27;s press release is framed as an operational guidance for National Security Systems and points readers to the agency&\#x27;s PQC Resource Hub for technical guidance and implementation materials.

**「Concrete consequence」** Organizations that handle long‑lived or highly sensitive secrets should treat PQC migration as high priority: perform an inventory of where current cryptography protects long‑term data, begin interoperability testing of PQC libraries and protocols \(TLS, VPNs, code signing, key management\), and coordinate certificate and hardware crypto updates with vendors and cloud providers to avoid compatibility gaps during rollout.

**「Community reaction」** Commenters noted a related NSA statement \(reported by RobinL\) saying recent advances do not present an immediate, widespread threat while still urging expeditious upgrades; others \(6thbit, bananaquant\) argued the advisory is largely about preventing data harvesting for future decryption and will accelerate enterprise and cloud providers’ PQC timetables, with some participants raising practical concerns about defaults and migration complexity.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://www.nsa.gov/cybersecurity/post-quantum-cryptography-resource-hub/">Post-Quantum Cryptography Resource Hub</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum`, `#security`, `#infrastructure`, `#policy`

---

<a id="item-tech-news-2"></a>
### [The Bitter Lesson Ate Your AI Factory](https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/) ⭐️ 8.0/10

A commentary argued that Sutton&\#x27;s &quot;The Bitter Lesson&quot; — the idea that scale and general computation often outpace human-engineered solutions — undermines modern &quot;AI factory&quot; practices that rely on engineered specs, multi-stage review workflows, and extensive pipeline tooling. The author applied that heuristic to contemporary model-first development and claimed models can replace parts of the factory \(for example reviewer roles and heavy spec work\); this is an opinion piece rather than new experimental evidence. The post provoked active, technical discussion among engineers about model behavior, tooling cost trade-offs, and historical analogies \(including chess-engine improvements versus human design\).

hackernews · adtovkat · Dec 2, 11:52 · [Discussion](https://news.ycombinator.com/item?id=50727922)

**「Background」** The “Bitter Lesson” is the idea, summarized in the linked post, that adding domain knowledge, harnesses, or bespoke workflows on top of models is eventually outperformed by simply scaling or improving general models. The blog applies that heuristic to contemporary “AI factory” tooling—arguing those engineering layers will be eclipsed by larger, smarter models—and that claim is what sparked the technical discussion on Hacker News.

**「Practical consequence」** Practitioners and teams that maintain complex &quot;AI factory&quot; tooling should re-evaluate whether to keep investing in bespoke pipelines or to allocate more resources to systematic model benchmarking and short feedback cycles; a concrete action is to run controlled comparisons of model-only workflows versus factory-enhanced workflows that track cost, latency, and failure modes. Be aware that several commenters reported rapid model evolution can make custom tooling obsolete quickly, so teams should design automatable, versioned experiments and guardrails rather than large inflexible platforms.

**「Notable points from comments」** Some commenters pushed back, arguing that human-authored specs and domain expertise remain necessary for complex, safety-critical, or tightly specified tasks rather than &quot;vibe-coding&quot; shortcuts. Others noted historical counterexamples — for instance, improvements in chess engines that stemmed from algorithmic logic rather than pure scaling — and skeptics questioned specific model-capability claims \(mentions of Opus 5.5, Claude, Gemini, Neon 4, and Sol 6.2 appeared in debate\).

<details><summary>References</summary>
<ul>
<li><a href="https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/">The Bitter Lesson Ate Your AI Factory - Stanislav Zmiev&#x27;s blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50727922">The Bitter Lesson Ate Your AI Factory | Hacker News</a></li>

</ul>
</details>

**Tags**: `#AI strategy`, `#ML engineering`, `#industry trends`, `#model evaluation`

---

<a id="item-tech-news-3"></a>
### [ty 1.0: fast Python type checker](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral released ty 1.0, a fast Python type checker they now &quot;recommend for production use.&quot; The announcement claims ty is the default and most widely-deployed type checker at OpenAI and reports a median 24× speedup and a 73% reduction in peak memory usage from their internal migration. ty also includes built-in Django support when the third-party django-types package is installed. These performance and deployment figures are reported by Astral in the project announcement rather than independently verified.

rss · Simon Willison · Dec 1, 21:53

**「What a Python type checker does」** A Python type checker analyzes code without executing it to find type errors, validate type annotations, and produce cross-file diagnostics that help catch bugs earlier in development. Astral is already known for high-performance, Rust-based Python tooling \(for example Ruff\), and ty is their new Rust-built type checker positioned as a faster alternative to established tools such as mypy and Pyright.

**「Immediate effect for users」** Teams running large Python codebases or costly CI type checks can expect potential reductions in runtime and memory use if Astral&\#x27;s claims hold for their projects, so trying ty in a CI job and measuring end-to-end time and RAM is a practical next step. Django projects should note that Django support requires installing the django-types package, and teams should validate compatibility with their existing type annotations and tooling before switching.

<details><summary>References</summary>
<ul>
<li><a href="https://astral.sh/blog">Blog | Astral</a></li>
<li><a href="https://news.lavx.hu/article/astral-releases-ty-1-0-a-rust-based-python-type-checker-now-running-at-openai">Astral releases ty 1.0, a Rust-based Python type checker now ...</a></li>

</ul>
</details>

**Tags**: `#python`, `#type-checker`, `#performance`, `#django`

---

<a id="item-tech-news-4"></a>
### [Amazon launches Ergo, 1.1T‑parameter open‑weight model](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 8.0/10

Amazon announced Ergo, its first self‑developed &quot;open‑weight&quot; large language model, at re:Invent on Dec 1. The model is reported to have 1.1 trillion total parameters and uses a mixture‑of‑experts \(MoE\) design that Amazon says activates about 55 billion parameters per token; Ergo is available through Amazon Bedrock and Amazon‑reported pricing is $1 per million input tokens and $3 per million output tokens. Amazon and press reports state Ergo ranks first or second among open‑weight models \(behind Kimi in some comparisons\) but remains behind closed models from OpenAI and Anthropic, and Amazon claims lower code‑execution costs versus specific competitors; those performance and cost claims are reported by the vendor and media and are not independently verified here.

telegram · zaihuapd · Dec 2, 02:00

**「Why &\#x27;open‑weight&\#x27; and MoE matter」** Open‑weight models publish their parameter weights so organizations can inspect, modify, fine‑tune, or run the model on their own infrastructure; reports say Amazon is offering Ergo as an open‑weight model that can run on Bedrock or on customer hardware. Mixture‑of‑experts \(MoE\) architectures partition a very large total parameter count into expert subnets so only a subset is active for any given token; Ergo is reported as a 1.1 trillion‑parameter MoE with about 55 billion active parameters per token, and published Bedrock prices of roughly $1 per million input tokens and $3 per million output tokens. 

**「Immediate consequences」** Organizations using AWS/Bedrock gain another high‑scale model option that is claimed to be open‑weight and cheaper for some workloads; teams should treat the vendor claims as unverified and benchmark Ergo on their own workloads before changing procurement. In particular, developers should verify token accounting and end‑to‑end cost on representative inference and code‑generation tasks, confirm Bedrock compatibility with their serving/inference stack \(MoE models can require different routing and resource patterns\), and review licensing and compliance terms before relying on the model for production.

<details><summary>References</summary>
<ul>
<li><a href="https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/">Amazon releases Ergo open - weights model for coding agents</a></li>
<li><a href="https://forklog.com/en/amazon-unveils-ergo-a-1-1-trillion-parameter-open-weight-ai-model/">Amazon unveils Ergo , a 1 . 1 trillion - parameter open - weight AI model</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html">AWS releases open - weight Ergo AI model after China crackdown...</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#open-weight-models`, `#amazon-bedrock`, `#moe-architecture`, `#model-economics`

---

<a id="item-tech-news-5"></a>
### [Tencent, Alibaba, ByteDance shift Nvidia budgets to domestic chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

Reuters reports Tencent, Alibaba and ByteDance are redirecting portions of their planned 2027 Nvidia chip and compute budgets to domestic suppliers after U.S. curbs on overseas high‑end data‑center compute rentals. Tencent — which had planned at least ¥300 billion for Nvidia chips — plans to move up to half of that budget to domestic vendors; Alibaba and ByteDance are making similar reallocations. The companies are increasing purchases from or investments in Huawei, Suiruan \(燧原科技\), Alibaba’s T‑Head \(平头哥\), Cambricon \(寒武纪\) and in‑house chip efforts. The report notes domestic advanced‑process capacity and constrained foundry expansion mean short‑term substitution will be limited, and firms expect lower overall spending next year and potential reductions to data‑center buildout targets \(Alibaba may cut about 20 GW from its long‑term target\).

telegram · zaihuapd · Dec 2, 05:34

**「Why U.S. export rules matter for Chinese cloud compute」** U.S. restrictions on renting high‑end overseas compute have tightened the channels Chinese cloud and platform companies use to obtain Nvidia GPUs for large AI training and inference clusters. Those firms had been planning major Nvidia purchases for 2027 and are now weighing domestic suppliers \(Huawei, 燧原科技, 平头哥, 寒武纪 and in‑house designs\), but China&\#x27;s limited advanced‑process foundry capacity and constrained domestic expansion mean short‑term substitution may be capacity‑limited.

**「Immediate consequence」** A concrete near‑term consequence is likely slower expansion of Nvidia GPU‑based capacity in China and reduced vendor spending: Tencent expects overall spending to fall next year and Alibaba may scale down its data‑center target by roughly 20 GW, so developers and cloud customers should begin testing and optimizing workloads for domestic, non‑Nvidia architectures given expected capacity limits and compatibility differences.

**Tags**: `#AI chips`, `#cloud infrastructure`, `#supply chain`, `#China tech policy`

---

<a id="item-tech-news-6"></a>
### [Microsoft: November Outlook outage may cost ~$500M](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 8.0/10

Microsoft said an Outlook outage in November lasted nearly a day and will slow Microsoft 365 commercial cloud revenue growth by about 1–2 percentage points; the company estimated the disruption could have cost roughly $500 million, according to the firm&\#x27;s commercial-business CEO 阿尔托夫 and a CNBC report. Microsoft said Europe and Asia were disproportionately affected and that it will make payments under its service‑level agreements. The company’s statement is the source of these estimates; the report does not include independently measured outage diagnostics or a technical root cause.

telegram · zaihuapd · Dec 2, 07:30

**「Why Outlook availability affects revenue」** Outlook is a core Microsoft 365 SaaS application whose availability directly influences commercial-cloud service performance and recognized revenue. Breaches of service‑level agreements typically lead Microsoft to issue customer credits or refunds, which are recorded as reductions to revenue and can therefore slow reported cloud‑growth percentages—effects that grow larger when outages hit many enterprise customers or whole regions.

**「Immediate consequences」** Because Microsoft expects a 1–2 point drag on Microsoft 365 commercial cloud growth and anticipates SLA payments, the outage will likely reduce near‑term reported commercial‑cloud revenue and trigger service‑credit remediation for affected customers. Organizations—especially those in Europe and Asia—should verify their SLA entitlements and review continuity or failover procedures for email-dependent workflows given the outage’s regional concentration.

**Tags**: `#outage`, `#cloud`, `#microsoft`, `#enterprise-software`, `#revenue-impact`

---

<a id="item-tech-news-7"></a>
### [TinyGo 0.45.0 released](https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0) ⭐️ 7.0/10

TinyGo 0.45.0 is a shipped compiler/runtime release that community posts report brings platform and ecosystem improvements, notably better macOS and JS/WASM support and a merged BubbleTea integration. The release is aimed at embedded and WebAssembly Go users—examples in discussion mention Raspberry Pi Pico projects and running Go on WASM/JavaScript—with contributors saying the recent work unlocked new capabilities. Commenters also noted remaining limitations such as slow map performance and TinyGo’s intentionally narrower compatibility goals compared with the standard Go compiler.

hackernews · iaaan · Dec 2, 03:49 · [Discussion](https://news.ycombinator.com/item?id=50724771)

**「TinyGo&\#x27;s role and prior limitations」** TinyGo is an alternative Go compiler and runtime that targets microcontrollers and WebAssembly, trading full compatibility for smaller binaries and different runtime trade-offs compared with the standard Go toolchain. Prior to this release, missing reflection support and other compatibility gaps were the largest barriers to compiling and running some Go programs unchanged on TinyGo.

**「Concrete impact」** Mac users and developers targeting WebAssembly or JS can expect fewer friction points when building TinyGo projects, and projects that rely on BubbleTea \(TUI\) may now compile under TinyGo; teams should still test for runtime differences—particularly map performance and concurrency behavior—because TinyGo does not aim to compile every Go program or match the gc runtime’s behavior exactly.

**「Community notes」** Contributors highlighted intensive recent effort to get macOS and JS/WASM working and to merge BubbleTea support, while users praised TinyGo for Raspberry Pi Pico projects; some requested clearer ways to distinguish TinyGo projects from standard Go, and others reported practical limits such as slow maps.

<details><summary>References</summary>
<ul>
<li><a href="https://www.navsplace.net/tinygo-0-45-0-biggest-release-20261202/">TinyGo 0.45.0 is its biggest release yet - Navsplace</a></li>

</ul>
</details>

**Tags**: `#tinygo`, `#embedded`, `#wasm`, `#go`, `#release`

---

<a id="item-tech-news-8"></a>
### [CellGemma: DeepMind model for cancer therapy discovery](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind published CellGemma, a model presented as a tool to help accelerate discovery of new cancer therapies by predicting cellular responses from multimodal inputs \(chemical, cytokine, genetic and clinical\). Available on DeepMind’s models page, the project is described as a fine‑tuned large language model \(LLM\) applied to cellular data and compared against other predictive methods. Community reviewers on Hacker News have raised methodological concerns: several competing models reportedly do not outperform a simple mean‑shift baseline, and commenters suggested CellGemma may effectively reproduce mean expression within its context window rather than provide mechanistic predictions. These critiques imply the published claims should be treated cautiously until independent benchmarks and experimental validation are available.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「What CellGemma is and how it works」** DeepMind describes CellGemma as an open &\#x27;biological foundation model&\#x27; intended to predict how human cells respond to perturbations \(chemical, genetic, cytokine, or clinical\) to help accelerate discovery of cancer therapies, and the release includes a paper, Google Colab examples, and a Hugging Face download. Models of this type map perturbation descriptions to changes in cellular readouts \(for example, gene-expression profiles\); DeepMind&\#x27;s documentation explains a two-stage pipeline that pairs the CellGemma model with ExpressionDecoders to format perturbation prompts and decode predicted expression changes.

**「Impact」** Researchers and drug‑discovery teams should not use CellGemma’s predictions as sole evidence for prioritizing wet‑lab experiments without independent validation; the immediate, concrete action is to demand open benchmarks that include simple baselines \(for example, mean‑shift baselines\) and to require orthogonal experimental or mechanistic confirmation before committing resources. Model evaluators should re-run comparisons with the mean baseline, verify that baselines were given equivalent inputs, and request released code and data to reproduce reported results.

**「Community discussion」** Commenters highlighted methodological issues as the main concern: LarsDu88 argued many baselines do not beat a mean‑shift baseline and suggested CellGemma may be learning to output contextual mean expression; brunohaid and awongh voiced broader skepticism about high‑level, non‑mechanistic AI approaches to cellular biology. A smaller set of commenters expressed enthusiasm for DeepMind’s direction, but the prevailing thread emphasized caution and the need for stronger, reproducible validation.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer...</a></li>
<li><a href="https://gemma.ai/models/cellgemma/inference/">Predict cellular perturbations with CellGemma - Gemma Docs</a></li>

</ul>
</details>

**Tags**: `#AI-for-biology`, `#drug-discovery`, `#model-evaluation`, `#benchmarks`, `#community-skepticism`

---

<a id="item-tech-news-9"></a>
### [Code-driven AI illustrations beat text-to-image for editable assets](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

A Hacker News discussion around Simon Willison’s post argues that “code-driven” AI illustrations—where an LLM emits code \(for example Python for Blender or FreeCAD\) or drives scriptable image-editing apps—produce more useful, editable assets than conventional text-to-image model outputs. Commenters reported examples such as LLMs controlling Darktable and generating parameterized 3D or vector assets that are straightforward to tweak, and noted vendor choices \(one comment observed Anthropic has not released a text-to-image model\) make code-first generation a viable path for business customers. The emphasis is on editability and reproducible edits rather than photorealistic single-image quality.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Why code‑first illustrations matter」** The item explains that “code‑driven” AI illustrations are produced by language models that emit code \(for example SVG or scripting for 2D/3D tools\) which can be rendered and then directly edited as design assets. It argues that, as of mid‑2026, frontier LLMs have stronger visual reasoning and can generate more useful, editable designs \(diagrams, UIs, posters, and 3D assets\) from code than many conventional text‑to‑image models, while photorealism still generally favors dedicated image models.

**「Concrete consequence」** Designers and developers who need iterative, editable outputs can gain productivity by preferring LLM-driven, code-first workflows and by using tools with scripting or plugin APIs \(for example Blender, FreeCAD, Darktable, or host apps that accept automation\). Teams should verify that their toolchain supports the generated code or automation APIs and be prepared to review and constrain LLM-generated scripts for correctness and safety.

**「Main points from the thread」** The most useful disagreement was that while code-driven outputs are more editable and reproducible, some commenters argued their raw visual quality can be inferior to curated text-to-image art—others reported impressive, practical results of LLMs making sensible edits in Darktable or producing tweakable Blender/FreeCAD code. One commenter disclosed a strong bias toward building image-model–based design tools, and several participants emphasized the tradeoff between verifiable, parameterized assets and immediate pixel-perfect aesthetics.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code-driven AI illustrations are more useful than images from ...</a></li>

</ul>
</details>

**Tags**: `#ai-tooling`, `#generative-images`, `#design-workflow`, `#developer-tools`, `#industry-trends`

---

<a id="item-tech-news-10"></a>
### [ATProto Spaces public beta](https://atproto.com/blog/the-spaces-public-beta-is-now-live) ⭐️ 7.0/10

AT Protocol has launched Spaces as a public beta, adding a protocol-level model for private and selectively shared data. Under Spaces, private data is hosted on a user’s Personal Data Server \(PDS\) — including the popular Bluesky-hosted bsky.social — and can be attached to a “space” \(a group\) so members are granted permission to read that data from the owner’s PDS. The feature is presented as a platform capability for developers to build on rather than a single end-user product, and the announcement describes the beta as live rather than a future plan.

hackernews · pfraze · Dec 1, 19:07 · [Discussion](https://news.ycombinator.com/item?id=50719485)

**「Personal Data Servers and the prior public-only model」** AT Protocol stores user content on Personal Data Servers \(PDS\), and until now published records on the network were public and commonly mirrored across the decentralized network. The Spaces feature builds on the PDS model by adding a mechanism to attach private, selectively shared data to a named &quot;space&quot; on a user&\#x27;s PDS, so membership grants other users permission to read that data from the host PDS.

**「Immediate consequence for developers and apps」** Developers can now build group-scoped private applications on AT Protocol where data remains on individual PDSs and is readable only by space members; as a result, apps and tooling must implement the Spaces permission and membership model and cannot rely on the previous public, widely mirrored data model for replication or moderation.

**「Community reactions」** Comments express strong enthusiasm and early hands-on use: some developers report using the Spaces alpha for small friend-group apps and point to a visual guide to understand how spaces work, while others suggest features like encrypted ‘box’ storage or using Spaces to enable private repos for projects like tangled.org.

<details><summary>References</summary>
<ul>
<li><a href="https://atproto.com/blog/the-spaces-public-beta-is-now-live">The Spaces Public Beta is Now Live - AT Protocol</a></li>

</ul>
</details>

**Tags**: `#decentralized-protocols`, `#privacy`, `#social-networking`, `#developer-tools`, `#beta-release`

---

<a id="item-tech-news-11"></a>
### [Datasette adds browser-streamed large CSV imports](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/) ⭐️ 7.0/10

Datasette 1.0a46 adds a browser-based large CSV/TSV import feature that streams and parses files in the browser and sends batched inserts to Datasette&\#x27;s insert API. The post demonstrates importing 26,000 iNaturalist rows in a few seconds and also shows a new UI for selecting and reordering table columns and for faceting the imported data. The announcement says files of &quot;any size&quot; can be uploaded this way; the blog post is truncated and does not include full implementation or limit details such as batch sizes, authentication, or browser compatibility.

rss · Simon Willison · Dec 1, 23:59

**「Browser streaming and batched inserts」** Datasette exposes a browser upload tool and an HTTP insert API that clients can call to add rows to a table. Streaming CSV/TSV parsing in the browser combined with sending records to the insert API in batches avoids building a single large request or loading the entire file into memory, which is the technical approach that enables reliably importing very large files.

**「Impact for users」** Users can now ingest large CSV/TSV datasets directly from a browser without server-side preprocessing, which simplifies ad-hoc uploads and speeds up trial imports; to use it, upgrade to Datasette 1.0a46 and ensure the target instance exposes the insert API and is reachable from the browser. Be aware that this flow depends on client-side parsing and the insert API being accessible from the browser, so instances behind restrictive CORS policies or with the insert API disabled may need configuration changes before large uploads will work reliably.

**Tags**: `#datasette`, `#data-ingestion`, `#csv`, `#open-source`

---

<a id="item-tech-news-12"></a>
### [House GOP publishes five takeaways from Jensen Huang testimony](https://foreignaffairs.house.gov/news/press-releases/top-five-takeaways-from-jensen-huang-s-transcribed-interview-with-the-house-foreign-affairs-committee) ⭐️ 7.0/10

On Dec. 1, House Foreign Affairs Committee Republicans published five takeaways from NVIDIA CEO Jensen Huang&\#x27;s closed-door interview concerning chip sales, export compliance, and potential misuse. The committee&\#x27;s summary reports that Huang said he could not recall the volume of chips sold to &\#x27;Megaspeed&\#x27; or why shipments were stopped; did not remember whether he had complied with security/license reporting requirements; said he was not familiar with the chips&\#x27; military uses and left such judgments to the U.S. government; acknowledged having read reports of AI‑chip smuggling and did not deny smuggling could occur; and stated that export compliance and customer due diligence are handled by NVIDIA&\#x27;s Chief Legal Officer, Teter. The release also notes that Teter is scheduled to be questioned on Dec. 2.

telegram · zaihuapd · Dec 2, 06:00

**「Context: congressional transcribed interviews on chip exports」** The House Foreign Affairs Committee conducted transcribed interviews with NVIDIA CEO Jensen Huang \(scheduled for December 1\) and planned a transcribed interview with NVIDIA’s general counsel \(scheduled for December 2\) as part of oversight into chip sales and export compliance.  The committee concurrently sent a letter to the Commerce Department seeking information about alleged chip smuggling and export licenses tied to firms named Megaspeed and Speedmatrix, framing the interviews as part of that investigation.

**「Immediate consequence」** Because the committee has publicized these takeaways and scheduled NVIDIA&\#x27;s Chief Legal Officer to testify the next day, congressional oversight will proceed to seek more detailed compliance records; NVIDIA and other firms involved in AI‑chip distribution should expect follow-up document requests and targeted questioning about export controls and due diligence processes.

<details><summary>References</summary>
<ul>
<li><a href="https://foreignaffairs.house.gov/">Republican Foreign Affairs Committee</a></li>
<li><a href="https://foreignaffairs.house.gov/news/press-releases/jensen-huang-and-nvidia-agree-to-appear-before-congress">Jensen Huang and Nvidia Agree to Appear Before Congress</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#AI chips`, `#NVIDIA`, `#supply chain`, `#regulation`

---

<a id="item-tech-news-13"></a>
### [CAS Aerospace Institute reports 1 Tbps satellite-to-ground laser link](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Chinese Academy of Sciences&\#x27; Aerospace Information Innovation Research Institute reported a ground experiment at the Miyun remote‑sensing satellite ground station that achieved a laser downlink rate up to 1 Tbps. The team says the test ran under strong atmospheric turbulence, maintained hour‑level zero‑error operation, and sustained transmission efficiency above 95%. The researchers present the setup as a candidate technology for remote‑sensing satellites and 6G satellite networks; this account is a research team announcement and has not been independently verified.

telegram · zaihuapd · Dec 2, 10:40

**「Why atmospheric turbulence matters for satellite laser links」** Satellite-to-ground laser \(free-space optical\) communication uses narrow optical beams to carry far more data than radio links but is strongly affected by atmospheric effects: turbulence, scintillation, beam wander, and cloud attenuation all increase bit errors and reduce availability. Because those effects make sustained, error-free high-throughput operation difficult in real-world conditions, demonstrations claiming hour-level zero-error performance and &gt;95% transmission efficiency under “strong” turbulence are the key technical claim that distinguishes a lab demonstration from a candidate operational link; the supplied report is the primary account of this experiment and does not include independent verification here.

**「Immediate consequence」** If validated, the result suggests free‑space optical links could provide Tbps‑class downlinks for remote‑sensing and next‑generation satellite networks, so satellite operators and 6G system designers should plan independent field trials across different orbits and weather conditions and evaluate ground‑station upgrades for precise pointing, acquisition and tracking \(PAT\) and atmospheric mitigation.

**Tags**: `#laser-communication`, `#free-space-optical`, `#satellite-communications`, `#6G`, `#remote-sensing`

---

<a id="item-tech-news-14"></a>
### [Xiaomi-Robotics-U1: embodied multi-view generation and editing model](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-U1 on Dec 2, an embodied intelligence model that unifies multi-view generation and editing and explicitly supports five edit operations: transfer, replace, add, remove, and move. Xiaomi says the model achieved the highest scores on their self-built evaluation set for overall score, instruction following, and multi-view consistency. The company reports that, when training a model they call Xiaomi-Robotics-1 with editing data from 1–8 hours of real demonstrations, average success on the five tasks in unseen environments rose from 11.1% to 82.2%. These results are presented as Xiaomi&\#x27;s in-house claims with few technical details and no independent validation or public-availability statement in the report.

telegram · zaihuapd · Dec 2, 11:42

**「Prerequisite concept」** Embodied multi-view generation-and-editing models combine multi-view image synthesis \(producing consistent images of a scene from different camera viewpoints\) with instruction-conditioned editing so a robot or agent can alter objects’ appearance, placement, or existence while preserving cross-view consistency. They are typically trained or fine-tuned with demonstrations or paired data and are evaluated on instruction following, multi-view consistency, and task success — the capabilities Xiaomi presents for its Robotics-U1 model. Early coverage described Xiaomi Robotics-U1 as an AI model meant to train robots using text commands and generated images.

**「Concrete consequence」** If reproducible, the claim implies modest amounts of real demonstration data \(1–8 hours\) can substantially improve embodied multi-view editing performance, so teams experimenting with multi-view generation/editing should plan to collect and validate similar real-demo datasets and run independent benchmarks before relying on the model for production tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://gagadget.com/ru/736777-tekstovyie-komandyi-vmesto-let-trenirovok-xiaomi-predstavila-ii-model-robotics-u1-dlya-obucheniya-robotov/">Xiaomi Robotics - U 1 : новая ИИ-модель для обучения роботов</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#multi-view-generation`, `#embodied-ai`, `#model-release`, `#evaluation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Warren Buffett dies at 96](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 10.0/10

Warren Buffett died at age 96, his death announced by Berkshire Hathaway; CNBC reports the company closed Tuesday with a $1.2 trillion market capitalization.

rss · CNBC Finance · Dec 2, 01:10

**「background」** Before his death, Buffett had already handed day-to-day control of Berkshire Hathaway to Greg Abel—who succeeded him as CEO when Buffett stepped down at the end of 2025—and in September 2026 Buffett moved to chairman emeritus while remaining on the board and his son Howard Buffett became chairman.

**「impact」** Berkshire Hathaway shareholders and markets face an already-completed leadership transition — Greg Abel succeeded Buffett as CEO at the end of 2025 and Howard Buffett became chairman in September 2026 — and Buffett’s plan to distribute his Berkshire wealth by 2034 implies large future transfers to four family-linked foundations, according to the article.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/retail-consumer/berkshire-hathaway-names-warren-buffett-chairman-emeritus-2026-09-18/">Warren Buffett steps down as Berkshire chairman, replaced by ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html">Warren Buffett dies at age 96 - CNBC</a></li>

</ul>
</details>

**Tags**: `#Warren Buffett`, `#Berkshire Hathaway`, `#Markets`, `#Corporate leadership`, `#Philanthropy`

---

<a id="item-finance-news-2"></a>
### [China to require export licences for large humanoid robots from Dec. 29](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 8.0/10

China will require exporters to obtain a Commerce Ministry licence from Dec. 29 for humanoid robots that weigh at least 80 kilograms \(about 177 pounds\) with a battery or at least 65 kilograms without a battery, and for related hardware and software including data-acquisition and model-training systems and operating systems for legged robots and dexterous hands; the move was announced by the Commerce Ministry and Customs Agency on national-security grounds.

rss · CNBC Finance · Dec 2, 13:11

**「background」** China’s commerce ministry and customs agency said that, effective Dec. 29, exports of large legged humanoid robots and related hardware and software will need an export licence — targeting machines that meet thresholds such as weight \(at least 80 kg with a battery or 65 kg without\), the ability to operate in extreme temperatures, certain joint types or specified performance speeds — and citing national security concerns.

**「impact」** The rule most directly affects Chinese humanoid-robot manufacturers and their foreign customers: exporters will face added licensing and compliance costs that analysts say can accelerate supply-chain diversification, and some listed robotics firms saw immediate share declines \(Unitree down &gt;8%, UBTech down &gt;3%\) after the announcement.

<details><summary>References</summary>
<ul>
<li><a href="https://apnews.com/article/china-robots-military-us-export-5c50feae62b29f1343907cf921716242">China tightens export controls on advanced robots | AP News</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-30/china-curbs-some-humanoid-robot-exports-over-security-concerns">China Restricts Exports of Advanced Humanoid Robots on ...</a></li>
<li><a href="https://www.reuters.com/world/china-impose-export-controls-some-legged-robots-related-items-2026-11-30/">China imposes export controls on certain robots, Unitree ...</a></li>

</ul>
</details>

**Tags**: `#China`, `#export controls`, `#humanoid robots`, `#national security`, `#supply chain`

---

<a id="item-finance-news-3"></a>
### [US population could fall in 2026 for first time since 1790](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 8.0/10

US total population may decline in 2026 for the first annual drop since 1790, with the American Enterprise Institute and the Brookings Institution estimating a net migration outflow of about 615,000 people \(estimate\) and projecting this would lower 2026 GDP growth by 0.16–0.21 percentage points versus a baseline assuming roughly 1 million annual net inflow.

telegram · zaihuapd · Dec 2, 11:59

**「background」** The Census Bureau&\#x27;s 2023 projection had forecast that US population would not begin to fall until 2081.

**「impact」** The institutes link the smaller population—driven by about 615,000 net outflow—to a 0.16–0.21 percentage-point reduction in 2026 GDP growth, reflecting a lower population and workforce compared with the ~1 million net-inflow baseline.

**Tags**: `#demographics`, `#immigration policy`, `#GDP impact`, `#economic forecast`

---

<a id="item-finance-news-4"></a>
### [Jensen Huang&\#x27;s return spotlights talent, not just chips, in the U.S.-China AI race](https://www.cnbc.com/2026/11/25/jensen-huang-nvidia-ai-talent-race.html) ⭐️ 7.0/10

Jensen Huang&\#x27;s rapid return as Nvidia CEO after resigning on Nov. 12 and coming back on Nov. 23 shows the U.S.-China AI competition hinges on people as well as semiconductors, with U.S. engineers paid roughly two to three times the salaries of Chinese counterparts \(CNBC report\).

rss · CNBC Finance · Dec 2, 13:21

**「background」** Huang resigned on Nov. 12 after reports he had an affair with a woman U.S. intelligence reportedly links to Chinese intelligence, returned as Nvidia CEO on Nov. 23 \(lifting the stock\), and the episode underscored Carnegie Endowment research that China has overtaken the U.S. in share of global AI talent over the past three years.

**「impact」** Investors and AI companies face talent-flow and compensation pressures — CNBC reports job-switching can bring 25–30% pay bumps and some Chinese startups offer salaries like 1.4 million yuan \(~$210,000\) — which raises hiring costs and can shift where AI research and development locates.

<details><summary>References</summary>
<ul>
<li><a href="https://carnegieendowment.org/people/andrew-s-weiss">Andrew S . Weiss | Carnegie Endowment for International Peace</a></li>

</ul>
</details>

**Tags**: `#U.S.-China tech competition`, `#AI talent`, `#Nvidia`, `#Corporate governance`, `#Geopolitics`

---

<a id="item-finance-news-5"></a>
### [France Senate backs €5 daily fee for prisoners \(pending budget\)](http://weixin.sogou.com/weixin?type=2&amp;amp;query=%E7%95%8C%E9%9D%A2+%E6%B3%95%E5%9B%BD%E5%B0%86%E5%90%91%E5%9B%9A%E7%8A%AF%E6%94%B6%E7%9B%91%E7%A6%81%E8%B4%B9%EF%BC%8C%E6%AF%8F%E5%A4%A95%E6%AC%A7%E5%85%83) ⭐️ 7.0/10

France&\#x27;s Senate voted to approve a budget amendment requiring sentenced prisoners to pay a fixed incarceration fee of €5 per day, according to the report; the measure would take effect only if included in the final 2027 public budget.

telegram · zaihuapd · Dec 2, 03:30

**「background」** The conservative-majority French Senate adopted an amendment to the 2027 budget, proposed by Les Républicains, that would require prisoners serving a final sentence to pay a fixed contribution of €5 per day toward incarceration costs; the charge would take effect only if the amendment is kept in the final public budget.

**「Impact」** If enacted, the charge would directly affect sentenced prisoners \(and potentially their families\) by imposing a €5 daily payment while imprisoned.

<details><summary>References</summary>
<ul>
<li><a href="https://www.latribune.fr/article/banques-finance/32930611705287/budget-2027-le-senat-vote-une-taxe-de-cinq-euros-par-jour-pour-les-detenus-solvables">Budget 2027 : le Sénat vote une taxe de cinq euros par jour ...</a></li>
<li><a href="https://www.ledauphine.com/politique/2026/11/28/budget-2027-le-senat-veut-faire-payer-5-euros-par-jour-aux-detenus">Budget 2027 : le Sénat veut faire payer 5 euros par jour aux ...</a></li>
<li><a href="https://www.ouest-france.fr/societe/prison/budget-2027-le-senat-veut-taxer-les-detenus-qui-travaillent-ou-ont-des-ressources-suffisantes-a-hauteur-de-cinq-euros-par-jour-de-prison-2d526de2-eb2e-11f1-8e4e-f44a9b15a834">Budget 2027 : le Sénat veut taxer les détenus qui travaillent ...</a></li>

</ul>
</details>

**Tags**: `#France`, `#fiscal policy`, `#prison policy`, `#budget amendment`, `#public finance`

---