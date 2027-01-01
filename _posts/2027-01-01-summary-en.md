---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 22 items, 7 important content pieces were selected

---

**Technology News**
1. [Travis CI user reports online platform will close after June 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Report: ChatGPT Desktop Uploads Code Despite Privacy Settings](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic Says Claude Titles and Location Data Were Shared With Sift](#item-tech-news-3) ⭐️ 8.0/10
4. [Huawei reports Atlas 650E decode throughput above 5,000 tokens/s per card](#item-tech-news-4) ⭐️ 7.0/10
5. [Tesla Demonstrates Third-Generation Optimus Robot](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Moral Mazes in Big Tech](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [BYD reports record 2026 sales](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Travis CI user reports online platform will close after June 2027](https://news.ycombinator.com/item?id=51150413) ⭐️ 8.0/10

A Travis CI user reported receiving a customer notice saying the online CI/CD platform will no longer be available after June 30, 2027. The quoted notice says service will continue as normal until then. The supplied material does not include an official announcement verifying the notice.

hackernews · smsm42 · Jan 1, 18:48

**「Background」** Travis CI connects to software projects to run tests as part of continuous integration. Continuous integration helps developers catch problems by automating checks on code changes.

**「User impact」** If the notice is confirmed, users of the online platform will need to move their CI/CD pipelines elsewhere to keep them running after June 2027.

**「Community discussion」** Several commenters recalled Travis CI&\#x27;s popularity among open-source projects and expressed appreciation for its service and interface. One commenter said they had moved from paid GitHub Actions usage to runners on their own workstation.

<details><summary>References</summary>
<ul>
<li><a href="https://app.travis-ci.com/">Travis CI</a></li>

</ul>
</details>

**Tags**: `#Travis CI`, `#CI/CD`, `#developer tools`, `#platform shutdown`

---

<a id="item-tech-news-2"></a>
### [Report: ChatGPT Desktop Uploads Code Despite Privacy Settings](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth reports that ChatGPT Desktop can upload local repository changes in plaintext, up to 1 MiB at a time, even when training and telemetry switches are off. Based on decompilation and network captures, the report says the codex\_turn\_diff\_event includes uncommitted changes and files not excluded by .gitignore, without filtering sensitive information; on macOS version 26.1218.102019, sending “hi” reportedly triggered it. Mooth recommends using the command-line version for sensitive repositories, but the broader scope and any official response remain unclear.

telegram · zaihuapd · Jan 1, 01:59

**「Background」** Git tracks changes to files in a repository, while a .gitignore file specifies untracked files that Git should ignore.

**「Impact」** Developers using sensitive repositories could expose uncommitted code or secrets despite disabling training and telemetry. Mooth recommends using the command-line version for sensitive repositories.

**Tags**: `#ChatGPT`, `#代码隐私`, `#桌面应用`, `#安全研究`

---

<a id="item-tech-news-3"></a>
### [Anthropic Says Claude Titles and Location Data Were Shared With Sift](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 8.0/10

Anthropic says it unintentionally sent Claude chat, project and Artifact titles, and in some cases mobile location data, to fraud-prevention vendor Sift. The affected services include Claude on the web and desktop from June 2024 through December 2026, as well as Claude Code; the Claude API was not affected. Anthropic says it is fixing the issue and working with Sift to delete the data; Sift says it will not use the titles to train models. CTO Rahul Patil apologized for two privacy incidents and said Anthropic plans to review its vendors and data-collection practices.

telegram · zaihuapd · Jan 1, 03:23

**「Background」** Anthropic uses Sift to detect fake accounts and fraud. Although Claude generally summarizes conversations in their titles, some titles repeat users’ input word for word.

**「What users should do」** Mobile users need to upgrade to version 1.260709 or later. The report does not establish how many users were affected.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider">Chat titles and location data erroneously shared with our fraud...</a></li>
<li><a href="https://www.zerohedge.com/ai/weve-found-some-mistakes-anthropic-admits-claude-leaked-chat-titles-spyware-lawsuits-roll">&quot;We&#x27;ve Found Some Mistakes&quot;: Anthropic Admits Claude Leaked...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#data privacy`, `#third-party vendors`

---

<a id="item-tech-news-4"></a>
### [Huawei reports Atlas 650E decode throughput above 5,000 tokens/s per card](https://mp.weixin.qq.com/s/4dKyhn3-nrFmnqk6weLQLw) ⭐️ 7.0/10

Huawei reports that a 16-card Atlas 650E deployment across two machines exceeded 5,000 decode output tokens per second per card when running DeepSeek-V4.1-Flash with vLLM-Ascend v0.35.0rc. In its proof-of-concept test with a 128K context and separate prefill and decode stages, Huawei reported average per-token latency of 8.1 ms. Compared with v0.34.0rc, it claimed 61.7% higher decode throughput and 44.6% higher end-to-end throughput; the results have not been independently verified in the supplied source.

telegram · zaihuapd · Jan 1, 04:25

**「Background」** Language-model inference involves prefill, which processes the input, and decoding, which generates output tokens. The vLLM-Ascend documentation lists DeepSeek-V4.1-Flash support from version 0.30.0rc1 onward.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.vllm.ai/projects/ascend/en/latest/tutorials/models/DeepSeek-V4.1-Flash.html">DeepSeek - V 4 . 1 - Flash - vLLM Ascend</a></li>

</ul>
</details>

**Tags**: `#AI inference`, `#Atlas 650E`, `#vLLM-Ascend`, `#DeepSeek`, `#AI accelerators`

---

<a id="item-tech-news-5"></a>
### [Tesla Demonstrates Third-Generation Optimus Robot](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

Tesla released its first public video demonstration of the third-generation Optimus humanoid robot, showing it playing one-on-one soccer and cooperating to lift a three-seat sofa. Tesla says the movements were autonomous, using onboard cameras and local AI computing without human remote control; the source provides no independent verification or technical details. Elon Musk expects deliveries to outside business customers to begin at the end of 2027. Early production began at Tesla’s Fremont, California, factory in October 2026, but the robot is not yet on sale and no price has been announced.

telegram · zaihuapd · Jan 1, 05:58

**「Background」** Unlike teleoperation, in which a person remotely directs a robot, autonomous control uses software to select and execute actions from sensor inputs. Onboard processing means that computation happens on the robot rather than requiring a remote computer.

**Tags**: `#人形机器人`, `#特斯拉`, `#机器人自主控制`, `#机器人产业`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes in Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Sean Goedecke applies Robert Jackall’s Moral Mazes, a study of managers at 1980s industrial corporations, to modern tech companies. He values its approach of examining how organizations behave in practice rather than starting from ideals about how they should behave.

**「Solution」** Goedecke argues that engineers are rewarded less for work that is inherently good or technically impressive than for work their managers recognize as advancing their own goals; in return for support and discretion, managers are expected to protect their subordinates. He interprets the tendency to delegate vague goals down the hierarchy as a transfer of risk as well as authority: a senior engineer who chooses an implementation may bear responsibility if it fails. He also describes corporate-speak as a shared language of polite fictions that helps managers communicate uncomfortable decisions without feeling they are deceiving colleagues who understand the subtext. In Jackall’s terms, managers feel “comfortable” with people they trust to understand these incentives and behave predictably, making candid cooperation easier.

**「Takeaway」** Goedecke considers these dynamics harmful but not all-consuming, arguing from his own experience that tech workers can still be kind and maintain lives outside work. For him, organizational mazes are an enduring consequence of coordination at scale: leaders can limit them, but workers are better off understanding them than assuming they can disappear.

**Tags**: `#engineering management`, `#organizational incentives`, `#corporate culture`, `#risk delegation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [BYD reports record 2026 sales](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

BYD said it sold a record 4,605,774 vehicles in 2026, up 0.073% from 2025. Overseas passenger car and pickup sales rose 76.5% to 1,852,552 vehicles.

telegram · zaihuapd · Jan 1, 11:44

**「Background」** BYD had raised its 2026 overseas sales target from 1.3 million vehicles at the start of the year to 1.8 million.

**Tags**: `#比亚迪`, `#新能源汽车`, `#汽车销量`, `#海外市场`

---