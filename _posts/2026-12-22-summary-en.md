---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 41 items, 15 important content pieces were selected

---

**Technology News**
1. [Aurora Silicon beta targets Linux on M1–M6 Macs](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Sonnet 5.6 and Opus 5.6 Launch Alongside Research Restrictions](#item-tech-news-2) ⭐️ 8.0/10
3. [Samba fixes vulnerability exposing server memory to anonymous attackers](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenWrt 25.12.7 Fixes uhttpd Command Execution Vulnerability](#item-tech-news-4) ⭐️ 8.0/10
5. [AI Climate Study Models Emissions Above and Below a No-AI Baseline](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI Announces GPT-6.2 Cyber and Expands Daybreak Blue Alpha](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic Updates Claude Constitution for AI Collaboration](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic Pilots 14-Day Limit on AI-Assisted Capability Research](#item-tech-news-8) ⭐️ 7.0/10
9. [Git 2.98 Skips Ahead in Preparation for Git 3.0](#item-tech-news-9) ⭐️ 7.0/10
10. [IETF Draft Proposes Deprecating TLS 1.2](#item-tech-news-10) ⭐️ 7.0/10
11. [MiniMax Partners With Four EDA Firms on Chip Design](#item-tech-news-11) ⭐️ 7.0/10
12. [Kansas declares emergency after unemployment system cyberattack](#item-tech-news-12) ⭐️ 7.0/10
13. [SemiAnalysis Estimates Inner Mongolia Data Center Commitments at 34 GW](#item-tech-news-13) ⭐️ 7.0/10

**Technology Blog**
1. [Exploiting Activation Sparsity in Amazon Ergo](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [Insurers’ 2027 outlook after lower disaster losses](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Aurora Silicon beta targets Linux on M1–M6 Macs](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora Silicon has announced a beta for running Linux on Apple Silicon Macs, targeting generations M1 through M6. The supplied announcement does not detail which features work on each model.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** Apple Silicon Macs use the ARM64 architecture, and running Linux on them requires support for Apple-specific hardware. Asahi Linux previously worked on bringing Linux to these Macs.

**「User experiences」** One commenter reported good performance, battery life and sleep on M1, M4 and M5 machines, while cautioning that M3 gaming still needs optimization. Another said an M6 Mac mini setup was not painless, but that display and GPU issues were being patched quickly.

**Tags**: `#Linux`, `#Apple Silicon`, `#ARM64`, `#Hardware Support`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [Claude Sonnet 5.6 and Opus 5.6 Launch Alongside Research Restrictions](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic released Claude Sonnet 5.6 and Opus 5.6 at the same prices as their predecessors, alongside doubled usage limits and a free reset for subscribers over the holidays. Anthropic reports that the models outperform competitors on its own benchmarks. In an informal test, Simon Willison used Opus 5.6 to generate an HTML and JavaScript animation of San Francisco airport transforming into a robot.

rss · Simon Willison · Dec 21, 23:47

**「Why pretraining research is restricted」** Pretraining is the initial process of training a language model on large amounts of data. Anthropic says it plans to block pretraining research beginning with its next Opus model, citing the risk that advances could make powerful AI easier to build; its own research models are not subject to the same limits.

**「Research restrictions」** Anthropic says that, starting with its next Opus model, it will block research on large language model pretraining, while its own research models will not have those limits. The company cites safety concerns about accelerating AI development; Willison argues the restriction could also prevent outside researchers from catching up.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#large language models`, `#AI research`, `#model restrictions`

---

<a id="item-tech-news-3"></a>
### [Samba fixes vulnerability exposing server memory to anonymous attackers](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba released versions 4.25.4, 4.24.11 and 4.23.15 to fix CVE-2026-125632, a vulnerability rated CVSS 9.8 that affects versions since 3.4.0. An unauthenticated attacker can reportedly read up to 8 KiB of server memory per request, potentially exposing password hashes and enabling domain controller takeover.

telegram · zaihuapd · Dec 22, 06:31

**「Background」** Samba provides SMB network services. By default, its “restrict anonymous” setting allows anonymous SMB sessions to connect to IPC$ and query built-in services through the svcctl pipe.

**「What administrators should do」** Administrators should update affected installations and change relevant passwords if they suspect an attack, because credentials exposed before the update remain valid. Setting “restrict anonymous = 2” only blocks anonymous attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>

</ul>
</details>

**Tags**: `#Samba`, `#安全漏洞`, `#内存泄露`, `#系统管理`

---

<a id="item-tech-news-4"></a>
### [OpenWrt 25.12.7 Fixes uhttpd Command Execution Vulnerability](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 25.12.7 fixes a uhttpd vulnerability rated 9.8 on the CVSS scale that could let someone with access to a router’s web interface execute commands as root without logging in. The project says the affected code dates to 2013 and all versions with uhttpd-mod-ubus are affected. Root command execution has so far been demonstrated on only one build.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** uhttpd is OpenWrt’s web server; the affected component is its uhttpd-mod-ubus module.

**「Who is affected」** Users of affected installations should update to a supported, patched release where available; the unsupported 24.10 branch has no dedicated fix. The default firewall blocks internet access to the service, but attackers on a network that can reach the web interface could still exploit the vulnerability.

<details><summary>References</summary>
<ul>
<li><a href="https://threatlandscape.io/blog/openwrt-uhttpd-unauthenticated-root-rce-ghsa-788h-w5m4-j5xv">OpenWrt uhttpd RCE: Unauthenticated Root Flaw (CVSS 9.8)</a></li>

</ul>
</details>

**Tags**: `#OpenWrt`, `#漏洞修复`, `#路由器安全`, `#远程命令执行`

---

<a id="item-tech-news-5"></a>
### [AI Climate Study Models Emissions Above and Below a No-AI Baseline](https://skepticalscience.com/ai-worse-for-climate.html) ⭐️ 7.0/10

A reported study models cumulative global CO₂ emissions through 2040 ranging from 11% above to 1.4% below a baseline without AI impacts, depending on AI growth and policy intervention. The range comes from a commenter’s quotation of the paper; the study itself was not supplied for verification.

hackernews · lurtbancaster · Dec 22, 21:02 · [Discussion](https://news.ycombinator.com/item?id=51013474)

**「Background」** AI’s climate effects can include both data-center electricity use and indirect effects, such as AI tools used in fossil-fuel extraction. Emissions also depend on how data centers are powered and what climate policies apply.

**「Community discussion」** One commenter argued that the headline was misleading because the modeled range includes both higher and lower emissions. Another noted that the discussion includes indirect effects, such as AI tools improving fossil-fuel extraction, rather than only the electricity consumed by data centers.

<details><summary>References</summary>
<ul>
<li><a href="https://yaleclimateconnections.org/2026/12/ai-is-worse-for-the-climate-than-previously-known-studies-find/">AI is worse for the climate than previously known, studies find</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#climate change`, `#carbon emissions`, `#energy policy`

---

<a id="item-tech-news-6"></a>
### [OpenAI Announces GPT-6.2 Cyber and Expands Daybreak Blue Alpha](https://x.com/OpenAI/status/2135114759423078503) ⭐️ 7.0/10

OpenAI has announced GPT-6.2 Cyber, which it describes as its best model for finding exploits, writing patches and red-teaming fixes. The company reports an 82.7% Chrome arbitrary code execution rate on ExploitBench Plus, but the supplied report provides neither benchmark methodology nor independent verification. OpenAI is also expanding the Daybreak Blue alpha for GPT-6 Astra and GPT-6.1 Sol and plans to make more models available to defenders in the new year.

telegram · zaihuapd · Dec 22, 00:46

**「Background」** Arbitrary code execution \(ACE\) is the ability to make a target system run attacker-chosen instructions. In browser security, an ACE vulnerability can allow malicious content to run code on a user’s device.

**Tags**: `#OpenAI`, `#AI 安全`, `#漏洞利用`, `#基准测试`

---

<a id="item-tech-news-7"></a>
### [Anthropic Updates Claude Constitution for AI Collaboration](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic has updated Claude’s constitution with rules for collaborating with other AI systems, including identifying suspicious instructions, reporting misconduct, resisting peer pressure, and seeking human confirmation before potentially destructive actions. The rules also say Claude should not disclose issues without authorization and should stop if it cannot complete a task safely. Anthropic says it discontinued a training method that allowed unusual model behavior because it did not improve real-world safety, and established an internal channel for Claude to raise concerns while monitoring for signs of stress during training.

telegram · zaihuapd · Dec 22, 03:08

**「Background」** Claude’s constitution describes the character and behavior Anthropic aims to instill in Claude through training.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude’s constitution \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#AI安全`, `#AI智能体`

---

<a id="item-tech-news-8"></a>
### [Anthropic Pilots 14-Day Limit on AI-Assisted Capability Research](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic says it completed a 14-day pilot in which its new frontier model, Model 8, could be used for safety work but not capability research. Preliminary results showed that about 0.3% of usage went directly to restricted research, compared with about 12% for the previous frontier model in its first 14 days. The company says the pause is intended to give humans more time to oversee AI self-improvement; it sets and interprets the rules itself and may extend the waiting period.

telegram · zaihuapd · Dec 22, 03:43

**「Background」** AI self-improvement can involve using existing models to assist research aimed at making AI systems more capable. One concern is whether human oversight can keep pace with that process.

**Tags**: `#Anthropic`, `#AI 安全`, `#AI 治理`, `#模型自我改进`

---

<a id="item-tech-news-9"></a>
### [Git 2.98 Skips Ahead in Preparation for Git 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 improves push performance for large repositories and performance for repositories that share objects through alternates. The release contains 707 non-merge commits and adds a squash subcommand to git history. The version jumps from 2.56.1 to signal the approach of Git 3.0, which is planned after 2.99 with SHA-256 and reftable as defaults for new repositories and Rust required for source builds; no release date has been announced.

telegram · zaihuapd · Dec 22, 05:53

**「Background」** Git uses hashes to identify repository objects and references to track branches and tags. SHA-256 is an alternative to Git’s traditional SHA-1 object format, while reftable is an alternative format for storing references.

**Tags**: `#Git`, `#developer tools`, `#open source`, `#software releases`

---

<a id="item-tech-news-10"></a>
### [IETF Draft Proposes Deprecating TLS 1.2](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

TU Dresden researcher Muhammad Usama Sardar has submitted an individual IETF draft proposing that new applications stop using TLS 1.2 and move to TLS 1.3 with post-quantum cryptography support. The draft cites recent cryptanalysis advances and an NSA announcement, and proposes ending the TLS working group’s responsibility for emergency TLS 1.2 security fixes. RFC 9851 had already excluded post-quantum support for TLS 1.2 while allowing emergency fixes. The new proposal is not an approved standards change.

telegram · zaihuapd · Dec 22, 07:10

**「Background」** RFC 9851 placed TLS 1.2 in a feature freeze, excluding new post-quantum support while still allowing emergency fixes. A feature freeze is not the same as deprecation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/bok-mykola-725a6721a_softwarearchitecture-security-activity-7489936130138832897-rEdA">TLS 1 . 2 Feature Freeze: What It Means for Your Architecture | LinkedIn</a></li>
<li><a href="https://www.iana.org/assignments/tls-extensiontype-values">Transport Layer Security ( TLS ) Extensions</a></li>

</ul>
</details>

**Tags**: `#TLS`, `#IETF`, `#后量子密码`, `#网络安全`

---

<a id="item-tech-news-11"></a>
### [MiniMax Partners With Four EDA Firms on Chip Design](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax announced strategic partnerships with four Chinese electronic design automation \(EDA\) companies: 华大九天, 概伦电子, 鸿芯微纳 and 芯和半导体. It said its M4 model used seven domestic EDA tools to design a million-gate accelerator from RTL to a 55 nm layout, with FPGA validation. The company said the design has not yet completed signoff or tape-out.

telegram · zaihuapd · Dec 22, 10:15

**「Background」** Electronic design automation \(EDA\) tools help turn register-transfer-level \(RTL\) descriptions of a chip into a physical layout. FPGA validation tests a design on reconfigurable hardware, rather than on a manufactured chip.

**Tags**: `#AI agents`, `#electronic design automation`, `#chip design`, `#Chinese technology`

---

<a id="item-tech-news-12"></a>
### [Kansas declares emergency after unemployment system cyberattack](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

Kansas Governor Laura Kelly declared a disaster emergency on December 21 after a cyberattack forced the state’s unemployment insurance system offline, and temporarily relaxed deadlines for backdated benefit claims. The state labor department said Social Security numbers, bank account details and other information belonging to people who filed claims from July 1, 2018, through December 9, 2026, may have been exposed. The attack has been contained, but there is no timeline for full restoration; the source describes it as an AI cyberattack without explaining how AI was used. The executive order says similar attacks have affected unemployment insurance systems in more than 30 states.

telegram · zaihuapd · Dec 22, 12:01

**「Background」** Kansas regulations normally impose a two-week limit on filing unemployment insurance claims.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ntd.com/kansas-governor-declares-disaster-emergency-after-ai-driven-cyberattack-on-unemployment-system_1192517.html">Kansas Governor Declares Disaster Emergency After AI-Driven ...</a></li>

</ul>
</details>

**Tags**: `#网络安全`, `#人工智能`, `#数据泄露`, `#政府信息系统`

---

<a id="item-tech-news-13"></a>
### [SemiAnalysis Estimates Inner Mongolia Data Center Commitments at 34 GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis estimates that Inner Mongolia had about 34 GW of committed data center capacity as of November, including 25 GW in Ulanqab. It puts both delivered capacity and capacity under construction at about 4 GW each, and forecasts that operating capacity will triple between 2026 and 2028. The source does not explain the estimation method.

telegram · zaihuapd · Dec 22, 13:43

**「Background」** Data centers need transmission and grid infrastructure to bring electricity from generators to their campuses. Abundant local generation alone does not guarantee that power can reach them.

**「Impact」** The report identifies power transmission to data center campuses as a constraint and expects supply to be tight in 2027. Dedicated power facilities under construction are planned to support 7.6 GW of load, well below the estimated committed capacity.

**Tags**: `#数据中心`, `#AI 基础设施`, `#电力供应`, `#内蒙古`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity) ⭐️ 8.0/10

rss · vLLM Blog · Dec 22, 00:00

**「Background」** Amazon Ergo’s mixture-of-experts layers use squared ReLU, an activation function that turns negative values into exact zeros; at batch size 16, the authors measured 84–97% zeros in routed experts’ down-projection inputs. Dense decode kernels nevertheless load weight rows that may only be multiplied by zero, wasting memory bandwidth.

**「Solution」** The authors built experimental Hopper and Blackwell kernels that gather only needed weight rows, without pruning or fine-tuning, while accounting for the scales shared by groups of 4-bit weights. Hopper converts gathered weights to BF16 in software; Blackwell re-encodes them as 8-bit values so rows from different scale groups can be packed efficiently for tensor cores. On B300 at batch size 16, the 8-bit sparse kernel took 18.7 µs versus 25 µs for a 4-bit version: it read more data, but avoided much of the 4-bit kernel’s input preparation and processed far fewer rows. Integration mattered too: running sparse GEMM outside the fused MoE runner made GB200 decode 10–13% slower, so the authors inserted a hook that reused the runner’s existing routing and first matrix multiply. On AgentX, using separate 8×B200 nodes for prefill and decode, the prototype improved per-user decode speed by 7–10% across 4–32 coding-agent sessions at similar total throughput.

**「Takeaway」** The authors conclude that exact activation zeros can accelerate memory-bound decode, but realizing the gain depends on packing and integration costs as well as bytes skipped. As more tokens reach each expert, fewer rows can be skipped, and dense execution eventually wins; the experimental sparse path is off by default.

**Tags**: `#activation sparsity`, `#mixture of experts`, `#GPU kernels`, `#LLM inference`, `#quantization`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Insurers’ 2027 outlook after lower disaster losses](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

Swiss Re Institute estimates that global insured losses from natural disasters fell to $90 billion in 2026, from $112 billion in 2025. Aon’s Terence Williams expects competition to keep commercial insurance terms favorable for buyers across much of Asia in 2027.

rss · CNBC Finance · Dec 22, 05:53

**「Background」** Swiss Re attributed the decline in insured losses largely to an unusually quiet North Atlantic hurricane season.

**「Impact」** Aon estimates that 55% of the $204 billion in global economic losses from natural disasters in the first nine months of 2026 were uninsured, leaving businesses, governments and communities to bear those costs.

**Tags**: `#insurance`, `#catastrophe losses`, `#war-risk premiums`, `#insurance coverage gap`

---