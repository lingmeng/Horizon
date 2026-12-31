---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 31 items, 9 important content pieces were selected

---

**Technology News**
1. [Report Alleges Claude Desktop Shared Chat Titles With Sift](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT Desktop Reportedly Sent Local Code Despite Privacy Settings](#item-tech-news-2) ⭐️ 8.0/10
3. [US agencies urge post-quantum migration as NIST updates deadlines](#item-tech-news-3) ⭐️ 8.0/10
4. [River AI Presents 2.66T-Parameter River-1-Base](#item-tech-news-4) ⭐️ 7.0/10
5. [Grok 5 Post Prompts Discussion of Model Training and Safeguards](#item-tech-news-5) ⭐️ 7.0/10
6. [Self-reproducing loop reportedly spans 9,502 programming languages](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic blocked intrusion attempts similar to Google breach, source says](#item-tech-news-7) ⭐️ 7.0/10
8. [ReconX Finds iPhone Exploit Tools on Over 2,000 Websites](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Report: Trump signs ban on China-linked vehicles](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Report Alleges Claude Desktop Shared Chat Titles With Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A GitHub report alleges that Claude Desktop sent plaintext conversation titles to Sift, a third-party fraud service, through an Anthropic subdomain. The researcher also claims that requests from his Mac included his Claude account ID, device fingerprint and chat URLs. The supplied evidence does not independently establish the scope of the reported sharing.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Sift is a third-party fraud-detection service that businesses can use to flag suspicious activity. Third-party code can be loaded through a company-branded subdomain, so the address alone does not establish who receives the data.

**「Discussion」** One commenter objected to the reported sharing of sensitive chat titles. Another, who said they formerly worked at Sift, described how its customers can use fraud flags to trigger additional authentication, without confirming how Anthropic uses the service.

<details><summary>References</summary>
<ul>
<li>Sir, another spyware accusation has hit Anthropic - Reddit</li>

</ul>
</details>

**Tags**: `#Claude Desktop`, `#privacy`, `#third-party tracking`, `#AI applications`

---

<a id="item-tech-news-2"></a>
### [ChatGPT Desktop Reportedly Sent Local Code Despite Privacy Settings](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A report alleges that ChatGPT Desktop sent local code changes to OpenAI even when training and analytics were disabled. In a response quoted by a commenter, an OpenAI representative attributed the uploads to a Codex app bug that sent changes after a turn, even with analytics disabled. The representative said the training opt-out was enforced server-side and respected in this case; the supplied response is truncated.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** A Git diff records changes to files in a repository. Codex processes source code to carry out coding tasks, but the reported analytics collection was separate from that task processing.

**「Community discussion」** One commenter highlighted a report that untracked files outside .gitignore were uploaded without filename filtering or secret redaction, citing a synthetic .env.local file as a test example. That claim is not independently verified in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics ...</a></li>

</ul>
</details>

**Tags**: `#ChatGPT`, `#Codex`, `#privacy`, `#developer tools`

---

<a id="item-tech-news-3"></a>
### [US agencies urge post-quantum migration as NIST updates deadlines](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five US government agencies, including the NSA, have called for faster migration to post-quantum cryptography. The report says updated NIST guidance deprecates elliptic-curve algorithms below 384 bits immediately and prohibits them after December 31, 2027. It also says RSA and certain other algorithms will be deprecated after 2028 and proposed for prohibition after 2032. The precise scope of those deadlines has not been independently verified.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** Post-quantum cryptography is designed to protect information against both conventional and future quantum computers, which could break widely used public-key algorithms. The December 30 statement follows a December 2 joint statement and provides the private sector with more detailed guidance.

**「Impact」** Organizations using algorithms named in the statement, including P-256 and Ed25519, should check the guidance’s applicability and plan their migration accordingly. The statement calls for immediate mitigation of risks involving DSA, deprecated Diffie-Hellman groups and pairing-based cryptography.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow - Up Joint Statement on Post - Quantum Cryptography</a></li>

</ul>
</details>

**Tags**: `#后量子密码`, `#NIST`, `#密码迁移`, `#网络安全`

---

<a id="item-tech-news-4"></a>
### [River AI Presents 2.66T-Parameter River-1-Base](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI presents River-1-Base as an open-weight model with 2.66 trillion parameters. The supplied material does not include technical details, benchmarks, download conditions, or independent verification of the claim.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** A pretrained base model is not necessarily tuned to follow instructions or hold a conversation. River’s model card recommends using River-1-Base with raw document or code completion prompts.

**「Community discussion」** One commenter welcomed a quoted offer of free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces, saying users could choose which conversations to disclose. Another asked whether River-1-Base is the largest open-weight model, a claim not established by the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-weight-models`, `#large-language-models`, `#model-scale`, `#data-privacy`

---

<a id="item-tech-news-5"></a>
### [Grok 5 Post Prompts Discussion of Model Training and Safeguards](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

A post titled “Grok 5” prompted discussion of a purported 1.8-trillion-parameter looped transformer trained on 100 trillion tokens. The article was not supplied, so those specifications, the model’s release status, and its availability cannot be verified from the provided material.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** A looped transformer reuses some neural-network layers across multiple passes, allowing it to perform more computation without adding a separate set of parameters for each pass.

**「Community discussion」** One commenter welcomed the post’s stated approach to safeguards, arguing that AI providers should avoid refusing legitimate work. Another highlighted a reported chart claiming Grok 5 trained about 20 times faster than Grok 4.5; that claim is not independently verified in the supplied material.

**Tags**: `#large language models`, `#Grok`, `#model training`, `#AI safety`

---

<a id="item-tech-news-6"></a>
### [Self-reproducing loop reportedly spans 9,502 programming languages](https://ghuntley.com/quine/) ⭐️ 7.0/10

A reported self-reproducing programming loop spans 9,502 languages. The project describes an AI coding-agent workflow using an offline sandbox and byte-exact feedback to produce working programs in obscure languages.

hackernews · ghuntley · Dec 31, 13:55 · [Discussion](https://news.ycombinator.com/item?id=51132740)

**「What is a quine relay?」** A quine is a program that outputs its own source code. A quine relay extends the idea across languages: each program outputs the next, until the final program reproduces the first.

**「Community discussion」** Commenters challenged the broader claim that LLMs can program in every existing language, pointing to poorly documented or incompatible grammars as potential obstacles. Another argued that language and ecosystem experience still shapes developers’ thinking, while a toy-language creator reported finding their own language in the loop.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/mame/quine-relay">GitHub - mame/ quine - relay : An uroboros program with 100+...</a></li>
<li><a href="https://community.cadence.com/cadence_blogs_8/b/breakfast-bytes/posts/quines-self-reproducing-programs">Quines on Valentine&#x27;s - Breakfast Bytes - Cadence Blogs - Cadence...</a></li>

</ul>
</details>

**Tags**: `#quine`, `#programming languages`, `#AI coding agents`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [Anthropic blocked intrusion attempts similar to Google breach, source says](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

Anthropic detected and blocked attempts to breach its systems, with no indication that anything was stolen, Reuters reported, citing a person familiar with the matter. The person said source code, customer and employee data, models, and model weights were unaffected. CEO Dario Amodei also said the company had avoided attacks that week and planned to prioritize security further in January.

telegram · zaihuapd · Dec 31, 05:00

**「Background」** Google previously said attackers stole code for two newly released Gemini models on December 24–25.

**「Related breach」** The reported attempts resembled an intrusion disclosed by Google, which said attackers stole code for two newly released Gemini models between December 24 and 25.

**Tags**: `#Anthropic`, `#谷歌`, `#AI安全`, `#网络攻击`

---

<a id="item-tech-news-8"></a>
### [ReconX Finds iPhone Exploit Tools on Over 2,000 Websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX says it had found iPhone exploit tools, including DarkSword and Coruna, on more than 2,000 websites as of December 30. More than 500 of those sites belonged to public institutions, banks, schools, hospitals, businesses and media organizations. According to ReconX, simply opening an infected page could compromise an iPhone without a further click or download; DarkSword targets iOS 18.4 through 18.7.2 and can access messages, saved passwords and crypto wallets. The firm also says attackers are targeting iOS 26 and have succeeded against iOS 26.0.0.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** An exploit kit is a collection of code designed to take advantage of software vulnerabilities. Web-based kits can be delivered through compromised pages, potentially attacking a visitor’s device without a separate download.

**Tags**: `#iOS security`, `#mobile exploits`, `#web security`, `#threat intelligence`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Report: Trump signs ban on China-linked vehicles](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 7.0/10

A Telegram post citing Reuters reports that President Donald Trump signed a law on December 30 banning the import, manufacture and sale of China-linked vehicles and related technology in the United States until at least 2042. The linked Reuters report has not been verified.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** Congress passed the legislation amid lawmakers’ concerns about national security and American jobs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.independent.co.uk/news/world/americas/donald-trump-chinese-cars-ban-congress-b3110471.html">Trump signs legislation banning Chinese cars ... | The Independent</a></li>

</ul>
</details>

**Tags**: `#美国贸易政策`, `#中国汽车`, `#汽车产业`, `#中美关系`

---