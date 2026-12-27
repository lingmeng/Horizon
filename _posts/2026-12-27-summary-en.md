---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

> From 31 items, 9 important content pieces were selected

---

**Technology News**
1. [SK hynix starts HBM4E production with 32 GB stack](#item-tech-news-1) ⭐️ 8.0/10
2. [JSON Huang presents a GPU JSON parsing algorithm](#item-tech-news-2) ⭐️ 7.0/10
3. [Paper Reports Reduced-Round SHA-512 Collision Attacks](#item-tech-news-3) ⭐️ 7.0/10
4. [Asahi Linux publishes Linux 7.4 progress report](#item-tech-news-4) ⭐️ 7.0/10
5. [Nvidia AI Chips Use an Estimated 6–9% of Global EUV Capacity](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI Claims AI Proved Stronger Form of BSD Conjecture](#item-tech-news-6) ⭐️ 7.0/10
7. [Google DeepMind Begins Deploying Cryptanalysis Safeguards for Gemini](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [Why Coding Agents Still Need Human Engineers](#item-tech-blog-1) ⭐️ 5.0/10

**Financial News**
1. [China’s industrial profits rise 14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SK hynix starts HBM4E production with 32 GB stack](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK hynix says it has completed development of HBM4E memory for AI systems and started mass production ahead of schedule, beginning with an eight-layer, 32 GB version. The stack uses eight 32 Gb DRAM dies, a 12 nm base die and Advanced MR-MUF packaging. The company claims speeds above 16 Gbps per pin and over 20% better energy efficiency than HBM4. It began sampling a 12-layer, 48 GB version in June.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** High-bandwidth memory \(HBM\) uses vertically stacked DRAM dies and is used in AI accelerators. SK hynix began sampling a 12-layer, 48 GB HBM4E version in June.

**Tags**: `#HBM4E`, `#SK 海力士`, `#AI 硬件`, `#半导体制造`

---

<a id="item-tech-news-2"></a>
### [JSON Huang presents a GPU JSON parsing algorithm](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

JSON Huang presents an algorithm for parsing JSON on GPUs. The author says the series is intended to explain the algorithm and demonstrate the pleasant project, and that comparisons with the CPU parser simdjson are in progress; no benchmark results are provided in the supplied material.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** A JSON parser must distinguish structural characters from characters inside quoted strings, accounting for escaped quotes. A parallel prefix scan can help track parsing state across segments of input processed in parallel.

**「Discussion」** One commenter highlighted the use of parallel prefix sums and state machines. Another argued that GPU overhead could outweigh gains for small documents and called for measurements that include data-transfer costs.

**Tags**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance benchmarking`

---

<a id="item-tech-news-3"></a>
### [Paper Reports Reduced-Round SHA-512 Collision Attacks](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A paper reports collision attacks on reduced-round SHA-512; it does not report a break of the full 80-round algorithm. One commenter says the new work reaches 38 rounds, but the paper’s details were not supplied.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Background」** SHA-512 is a member of the SHA-2 family of cryptographic hash functions. A collision occurs when two different inputs produce the same hash; the full SHA-512 algorithm uses 80 steps.

**「Community discussion」** Commenters disagreed about how the reported progress compares with earlier work: one cited attacks on 57 rounds, while another emphasized improvements in the cost of finding 38-round collisions. The supplied discussion does not establish whether those attacks are directly comparable.

<details><summary>References</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>

</ul>
</details>

**Tags**: `#SHA-512`, `#cryptography`, `#hash functions`, `#security research`

---

<a id="item-tech-news-4"></a>
### [Asahi Linux publishes Linux 7.4 progress report](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux has published a progress report titled “Linux 7.4” about its work on Linux for Apple silicon. The report’s contents were not supplied, so its specific changes and their availability cannot be confirmed.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux works to bring Linux to Apple silicon hardware. Its developers contribute patches to the upstream Linux kernel, alongside reverse-engineering work on Apple hardware.

**「Community discussion」** Commenters praised the project’s detailed explanations of Apple hardware reverse engineering, including trackpad behavior and sample rates. One user said they were holding off installing Asahi Linux until Touch ID is supported.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7.4 - Asahi Linux</a></li>

</ul>
</details>

**Tags**: `#Asahi Linux`, `#Apple silicon`, `#Linux kernel`, `#Hardware reverse engineering`

---

<a id="item-tech-news-5"></a>
### [Nvidia AI Chips Use an Estimated 6–9% of Global EUV Capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI estimates that Nvidia AI chips use 6–9% of global extreme ultraviolet \(EUV\) lithography capacity, up from 1% in 2023. The supplied material does not include the estimate’s methodology, so its precision cannot be assessed.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** Extreme ultraviolet \(EUV\) lithography uses short-wavelength light to pattern tiny features on silicon wafers during advanced chip manufacturing.

**Tags**: `#AI hardware`, `#semiconductor manufacturing`, `#EUV lithography`, `#Nvidia`

---

<a id="item-tech-news-6"></a>
### [OpenAI Claims AI Proved Stronger Form of BSD Conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI says its internal AI has proved a stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture, one of the seven Millennium Prize Problems, and has published the result on GitHub. The claim came six days after a claimed proof of a weaker form; both proofs still require independent review and verification. The source reports that the model proposed two new mathematical theories during the work, one described across four accompanying papers.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer conjecture concerns the relationship between rational solutions to elliptic-curve equations and an associated mathematical function. According to the report, OpenAI announced a proof of a weaker form on December 19; that proof also awaits independent review.

**Tags**: `#人工智能`, `#数学研究`, `#BSD 猜想`, `#OpenAI`

---

<a id="item-tech-news-7"></a>
### [Google DeepMind Begins Deploying Cryptanalysis Safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind has begun deploying cryptanalysis safeguards for its latest Gemini models, Carbon and Neon, and plans to update its prohibited-use policy to ban using the models to weaken widely used encryption schemes. The company expects the safeguards to affect only a small number of requests and says uses such as post-quantum cryptography migration, security reviews, teaching, and mathematical proofs will remain allowed. DeepMind acknowledges that legitimate requests may be wrongly refused and says it is working to reduce false positives.

telegram · zaihuapd · Dec 27, 16:20

**「Background」** Cryptanalysis studies ways to break or weaken cryptographic protections. Post-quantum cryptography aims to protect information against attacks using future quantum computers.

**Tags**: `#Google DeepMind`, `#Gemini`, `#AI 安全`, `#密码分析`, `#后量子加密`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Why Coding Agents Still Need Human Engineers](https://seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers/) ⭐️ 5.0/10

rss · Sean Goedecke · Dec 27, 00:00

**「Background」** Sean Goedecke argues that managers should not yet replace software engineers with coding agents, despite the appeal of automated software factories. As a working engineer, he acknowledges his bias and says much of his case rests on firsthand experience rather than measurements.

**「Solution」** In his account, skilled engineers catch architectural mistakes, redirect agents toward company goals, and reject bad ideas that models may confidently defend. Without that oversight, he argues, unusual mistakes could persist and compound. He distinguishes demos from production systems, which must handle persistent data, customers’ conflicting demands, regulatory judgments, and maintenance over time. Whether agents can sustain software for years—or safely rewrite a system and migrate its data—is still unknown, whereas human teams have maintained profitable products for decades. Goedecke also points to continued engineering hiring at Anthropic and OpenAI as evidence that even leading AI labs still value human engineers, while conceding that AI could allow companies to employ fewer of them.

**「Takeaway」** Goedecke sees the current moment as a “centaur age”: human expertise and AI agents are more effective together than either is alone. Replacing engineering teams entirely, he argues, would trade possible short-term savings for an untested long-term risk.

**Tags**: `#AI coding agents`, `#software engineering`, `#technical management`, `#software maintenance`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China’s industrial profits rise 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

China’s industrial profits rose 14.8% year on year in the first 11 months of 2026, according to the National Bureau of Statistics. Electronic equipment manufacturers’ profits rose 103.1% over the same period.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** China’s statistics bureau attributed the industrial profit growth to continued demand for artificial-intelligence-related equipment, though the report provided no detailed evidence for the link.

**Tags**: `#中国经济`, `#工业企业利润`, `#电子设备制造`, `#国家统计局`

---