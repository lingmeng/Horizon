---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 29 items, 6 important content pieces were selected

---

**Technology News**
1. [1Password reportedly plans to stop using corporate Linux devices](#item-tech-news-1) ⭐️ 7.0/10
2. [Anthropic Plans Claude Restrictions on LLM Pretraining Research](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenAI Reports AI-Written Etched Kernel Reached 97% of Roofline](#item-tech-news-3) ⭐️ 7.0/10
4. [CNBlogs Fined 1 Million Yuan Over Mass AI Search Content](#item-tech-news-4) ⭐️ 7.0/10
5. [Microsoft Plans WHCP Signing Requirement for Production Windows Drivers](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [China sets deadlines for bank and insurance complaints](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [1Password reportedly plans to stop using corporate Linux devices](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password reportedly plans to stop using Linux corporate devices after a breach involving a fake job interview. The incident involved a malicious coding exercise and a stolen GitHub authentication token; the supplied account does not say when the device-policy change will take effect.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**「Background」** The developer reportedly ran the malicious coding exercise on a personal computer. A stolen GitHub token then enabled the attacker to bypass code review and steal customer account records.

**「Community discussion」** Commenters questioned whether Linux was central to the incident, pointing instead to alleged release-process gaps and remote-access controls. Another commenter argued that corporate device management is more difficult on Linux than on Macs.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html">1 Password Hack Began With a Fake Job Interview and Led to...</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#linux`, `#device-management`, `#social-engineering`

---

<a id="item-tech-news-2"></a>
### [Anthropic Plans Claude Restrictions on LLM Pretraining Research](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 7.0/10

According to a Telegram report, Anthropic plans to restrict assistance with large language model pretraining research starting with its next Opus model, covering training data, tokenizers, architecture, optimizers and scaling. The report says the restrictions will be visible to users, with the app automatically falling back to an earlier Claude model; API developers can opt in to the fallback. Anthropic reportedly says it has adjusted training of public models since Claude Fable 5.2 to keep their capabilities in this area from substantially exceeding Claude Opus 5.5, while internal research models are exempt. Most reinforcement learning and kernel work, as well as non-LLM coding and machine learning, are not affected for now, though the company expects to add restrictions that could include reinforcement learning.

telegram · zaihuapd · Dec 19, 02:45

**「Background」** Pretraining is the initial stage in which a language model learns patterns from large datasets by adjusting its parameters. Tokenizers determine how text is broken into units, while optimizers govern how model parameters are updated.

**Tags**: `#Anthropic`, `#Claude`, `#大模型研究`, `#AI 安全`

---

<a id="item-tech-news-3"></a>
### [OpenAI Reports AI-Written Etched Kernel Reached 97% of Roofline](https://openai.com/index/faster-inference-with-etched/) ⭐️ 7.0/10

OpenAI says its model wrote a Kimi-K3 Gated MLA inference kernel from scratch for Etched hardware and optimized it to 97% of the roofline performance bound in 28 hours. The company says the model had not previously encountered the architecture but was given its documentation. On an already optimized Kimi-K3 workload, the model reportedly improved single-chip prefill throughput by 14.2% over 30 hours, with output cosine similarity above 0.999. OpenAI also reports DeepSeek-V3.1 671B decoding improvements of 27%, 49%, and 116% at concurrency levels of 1, 16, and 256 respectively, and a 21.25% improvement for Kimi KDA Decode at concurrency 8.

telegram · zaihuapd · Dec 19, 04:18

**「Background」** An inference kernel is a low-level routine that performs part of a model’s computation on specific hardware. The roofline model estimates a performance ceiling based on a chip’s compute capacity and memory bandwidth.

**Tags**: `#AI inference`, `#kernel optimization`, `#AI hardware`, `#automated programming`

---

<a id="item-tech-news-4"></a>
### [CNBlogs Fined 1 Million Yuan Over Mass AI Search Content](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

CNBlogs’ operator was fined 1 million yuan after allegedly allowing clients to publish roughly 1.7 million false or noncompliant promotional articles intended to influence AI-generated search results. The reported volume averaged more than 4,000 posts per day at about 3 yuan per post. Regulators also ordered the platform to stop paid posting and remove the articles; the report did not establish how effectively they influenced AI outputs.

telegram · zaihuapd · Dec 19, 10:32

**「Background」** Generative engine optimization \(GEO\) aims to increase the visibility of content in AI-generated answers, rather than just in traditional search results.

**Tags**: `#AI搜索`, `#内容污染`, `#生成式引擎优化`, `#平台监管`

---

<a id="item-tech-news-5"></a>
### [Microsoft Plans WHCP Signing Requirement for Production Windows Drivers](https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417) ⭐️ 7.0/10

Microsoft plans to require production drivers for retail Windows devices to pass Hardware Lab Kit \(HLK\) tests and obtain Windows Hardware Compatibility Program \(WHCP\) signatures starting in the second half of 2027. Attestation signing will remain available for testing and prerelease validation. Microsoft also plans to phase out attestation signing for non-Plug and Play software drivers in the first half of 2028, with new partners beginning the transition in the second half of 2027. Drivers already signed and installed are unaffected, but Microsoft has not determined how retail devices will handle attestation-signed drivers in the future.

telegram · zaihuapd · Dec 19, 13:16

**「Background」** Windows offers attestation signing and Windows Hardware Compatibility Program \(WHCP\) signing as separate routes for drivers. WHCP certification uses the Hardware Lab Kit \(HLK\) to test drivers.

<details><summary>References</summary>
<ul>
<li><a href="https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417">Driver Certification Requirements Are Changing: Attestation ...</a></li>

</ul>
</details>

**Tags**: `#Windows`, `#device drivers`, `#WHCP`, `#driver signing`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China sets deadlines for bank and insurance complaints](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

China’s financial regulator issued rules requiring banks and insurers to resolve straightforward consumer complaints within 10 working days.

telegram · zaihuapd · Dec 19, 10:20

**「Background」** Consumers dissatisfied with a complaint decision can request a review by the institution’s next-higher office within 30 days, up to its headquarters.

**「Impact」** Consumers dissatisfied with an outcome can request a review by the institution’s next higher level within 30 days, up to its headquarters.

**Tags**: `#金融监管`, `#消费者保护`, `#银行业`, `#保险业`

---