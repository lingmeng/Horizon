---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 31 items, 8 important content pieces were selected

---

**Technology News**
1. [Reported anacron upstream backdoor affects versions 2.3-46 through 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Arm Hackintosh Uses Metal Driver for AMD RDNA3 GPUs](#item-tech-news-2) ⭐️ 7.0/10
3. [Dutch Court Orders Meta to Halt Smart Glasses Sales](#item-tech-news-3) ⭐️ 7.0/10
4. [Huang Says Nvidia Plans to Become a Frontier AI Model Company](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI adds sound generation to ChatGPT and Codex](#item-tech-news-5) ⭐️ 7.0/10
6. [Tencent Releases Open-Source Hy4.1 Flash](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [US announces six-month extension of China trade truce](#item-finance-news-1) ⭐️ 7.0/10
2. [Dreame Shelves Hong Kong Listing Plan](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported anacron upstream backdoor affects versions 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

An upstream anacron backdoor was reportedly present from December 2025 and affects versions 2.3-46 through 2.3-53. The linked source content was unavailable, so the mechanism and full scope could not be verified from the supplied material.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a Unix utility for scheduling periodic jobs. Unlike traditional cron, it can run jobs missed while a machine was powered off.

**「Community discussion」** One commenter reported that Ubuntu 26.10 and Kali Linux shipped affected packages, while Debian stable releases did not; Debian testing and sid may be affected. Another cautioned that searching for 4,096-byte files in /tmp could miss evidence after the backdoor has run because mail headers change the file size.

**Tags**: `#supply-chain-security`, `#anacron`, `#linux`, `#backdoor`

---

<a id="item-tech-news-2"></a>
### [Arm Hackintosh Uses Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

An Arm-based Hackintosh has been demonstrated with a Metal driver for AMD RDNA3 GPUs. The available description does not establish how complete the driver is or how it was implemented.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** A Hackintosh runs macOS on non-Apple hardware; earlier setups generally used Intel processors, before Apple moved its Macs to Arm-based chips. Metal is Apple’s graphics and compute programming interface.

**「Community discussion」** A commenter said Metal lacks specifications for GPU driver authors and suggested testing the driver against the conformance suite in their metal2vulkan project. Another commenter described past difficulty diagnosing bug reports from unrecognized Hackintosh systems.

**Tags**: `#Hackintosh`, `#Arm`, `#Metal`, `#AMD RDNA3`, `#GPU drivers`

---

<a id="item-tech-news-3"></a>
### [Dutch Court Orders Meta to Halt Smart Glasses Sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court ordered Meta to halt sales of its smart glasses in the Netherlands. The supplied source provides limited detail about the ruling, including its timing and scope.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** Smart glasses can be used to record people without their knowledge or consent. In an excerpt of the ruling shared in the discussion, the judge noted that bystanders would have to distinguish the devices from ordinary glasses and look for an LED to tell whether they were being filmed.

**「Community discussion」** Commenters debated whether smart glasses place an unfair burden on bystanders to determine if they are being filmed. One questioned how the glasses differ from store surveillance cameras and other small recording devices.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over ...</a></li>

</ul>
</details>

**Tags**: `#Meta`, `#smart glasses`, `#privacy`, `#technology regulation`

---

<a id="item-tech-news-4"></a>
### [Huang Says Nvidia Plans to Become a Frontier AI Model Company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

Nvidia CEO Jensen Huang says the company will become a frontier AI model company, according to the report. The available material does not specify which models Nvidia plans to develop or when they might be released.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Nvidia is a major supplier of chips used to train and run AI models. Frontier models are systems intended to push the leading edge of AI capabilities, including language understanding and generation.

**「Community discussion」** One commenter welcomed potential competition for OpenAI and Anthropic but noted that Nvidia could end up competing with its existing customers. Another argued that robotics operators may prefer on-site inference hardware to reduce latency and keep robots running through internet outages.

**Tags**: `#Nvidia`, `#frontier AI models`, `#AI industry`, `#robotics`

---

<a id="item-tech-news-5"></a>
### [OpenAI adds sound generation to ChatGPT and Codex](https://deploymentsafety.openai.com/sound) ⭐️ 7.0/10

OpenAI has introduced text-to-sound generation in ChatGPT and Codex for users on Go and higher paid plans. A newly trained model can generate sound effects, ambient sounds, instrumental music and speech, but cannot edit existing recordings. The system screens content before and after generation and embeds Google DeepMind’s SynthID watermark; OpenAI says its lowest aggregate blocking rates were 96.3% for self-harm content and 96.6% for sexual content, though the source does not describe the testing methodology.

telegram · zaihuapd · Dec 24, 04:16

**「Background」** SynthID is Google DeepMind’s digital watermarking technology, designed to help identify AI-generated content by embedding signals in the media itself.

**Tags**: `#OpenAI`, `#声音生成`, `#ChatGPT`, `#AI 安全`

---

<a id="item-tech-news-6"></a>
### [Tencent Releases Open-Source Hy4.1 Flash](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167&amp;amp;signature=MaeB1Lm*NsHIONrjx0odosrgFnXSCctkWTL68FPNWgX2w*ZB6aSSiBAEoshe8fzK-BGJpYN90u2r3bWixE25RqcUQiHplk2peY3hsnK6*pIZ7USzto7ei6sFSIaDIsH4&amp;amp;new=1&amp;amp;poc_token=HN3ELGujhgsgIcDa4snq06FfJnSwH8w_cgv5Ho_c) ⭐️ 7.0/10

Tencent’s Hy team released and open-sourced Hy4.1 Flash, focusing on office work, front-end development and computer use. The model has 220 billion parameters, activates 12 billion per token, accepts text and image inputs, and supports a one-million-token context. Tencent reports a 74.9% task success rate on OSWorld 2.1, up 6.8 percentage points from Hy4 Flash. Pricing remains unchanged from Hy4 Flash; Tencent also updated its flagship Hy4 to reduce overthinking and token use without changing its price.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** OSWorld is a benchmark for testing whether AI agents can complete computer-use tasks. A model’s total parameter count differs from its active parameter count: the latter refers to the subset used to process each token.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent / Hy 4 . 1 - flash · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#open source`, `#computer use`, `#multimodal AI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US announces six-month extension of China trade truce](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

US Treasury Secretary Bessent said the US and China agreed to extend their trade truce by six months, from January 2027 to July 10, 2027; China has not confirmed the extension. The agreement, reached in October 2025, provided for lower tariffs and relaxed export restrictions, including on rare earths.

telegram · zaihuapd · Dec 24, 01:32

**「Background」** The countries agreed in October 2025 to maintain lower tariffs and ease export restrictions, including on rare earths; they previously extended the agreement in September to January 2027.

**Tags**: `#中美贸易`, `#关税`, `#出口管制`, `#供应链`

---

<a id="item-finance-news-2"></a>
### [Dreame Shelves Hong Kong Listing Plan](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Dreame has shelved its planned 2027 Hong Kong stock market listing and sought financial help from JD.com after funding for its expansion stalled, Reuters reported, citing people familiar with the matter.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame makes cleaning appliances and relied heavily on local government-backed funds for expansion; Reuters reported that approvals for such funds tightened in June.

**「Impact」** Internal software showed Dreame’s workforce fell by about 10,000 to 13,000 over four months, Reuters reported.

<details><summary>References</summary>
<ul>
<li><a href="https://chejiahao.autohome.com.cn/info/27167113">chejiahao.autohome.com.cn/info/27167113</a></li>

</ul>
</details>

**Tags**: `#追觅科技`, `#地方国资`, `#企业融资`, `#裁员`, `#京东`

---