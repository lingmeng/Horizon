---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 37 items, 15 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 Reports Security Fixes and Cryptography Changes](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy reportedly compromised](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux man-pages reportedly lose maintenance over funding](#item-tech-news-3) ⭐️ 8.0/10
4. [FastAPI adds MCP support through FastMCP](#item-tech-news-4) ⭐️ 8.0/10
5. [China’s first draft AI law submitted for legislative review](#item-tech-news-5) ⭐️ 8.0/10
6. [Cacti flaw allows administrator creation under certain nginx configurations](#item-tech-news-6) ⭐️ 8.0/10
7. [Anthropic Says Claude Desktop Device-Check Test Is Disabled](#item-tech-news-7) ⭐️ 7.0/10
8. [Conference talk examines hacking a Starlink user terminal](#item-tech-news-8) ⭐️ 7.0/10
9. [PineDrama reaches fifth on US free iPhone app chart](#item-tech-news-9) ⭐️ 7.0/10
10. [Japan Eases Equipment Rules for Driverless Vehicles](#item-tech-news-10) ⭐️ 7.0/10
11. [China Reports Trojan Targeting Windows AI Development Environments](#item-tech-news-11) ⭐️ 7.0/10
12. [Three Chinese Banks Plan Cybersecurity Budget Increases for 2027](#item-tech-news-12) ⭐️ 7.0/10

**Technology Blog**
1. [Running MAGI-2 on vLLM-Omni](#item-tech-blog-1) ⭐️ 9.0/10
2. [vLLM Ascend’s Hardware Plugin Architecture](#item-tech-blog-2) ⭐️ 8.0/10

**Financial News**
1. [AI, oil and interest rates shaped turbulent 2026](#item-finance-news-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 Reports Security Fixes and Cryptography Changes](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 includes numerous bug fixes, some with security impact, according to release notes quoted by a commenter. The notes describe the release as an initial response to uncertainty about classical cryptography, particularly finite-field cryptography and elliptic-curve cryptography over 256-bit prime fields. The supplied excerpt is truncated, so the specific fixes and cryptographic changes are unclear.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH implements the Secure Shell protocol, which uses cryptography to protect remote connections. According to the supplied release-note excerpt, OpenSSH 10.6 preceded 10.7 by approximately 2.5 months.

**Tags**: `#OpenSSH`, `#security updates`, `#cryptography`, `#software releases`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy reportedly compromised](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy, the official registry for Ansible collections, was reportedly compromised, but the supplied information does not establish the breach’s scope. A community commenter advised organizations to verify the integrity of collections downloaded since December 7, including those obtained through mirrors or caches.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry for Ansible collections, which package reusable automation content.

**「Check downloaded collections」** Organizations should verify the integrity of Ansible Galaxy collections downloaded since December 7, including through mirrors or caches, before running them. The scope of affected collections remains unclear.

**「Community discussion」** The commenter also linked to Ansible forum instructions for identifying installed collections and roles, their versions, paths, sources and installation dates.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li><a href="https://www.codewithkarani.com/blog/ansible-galaxy-breach-offline-check-collections-since-7-december">Ansible Galaxy breach: registry offline, check collections ...</a></li>

</ul>
</details>

**Tags**: `#Ansible`, `#Supply Chain Security`, `#Open Source`, `#Infrastructure Automation`

---

<a id="item-tech-news-3"></a>
### [Linux man-pages reportedly lose maintenance over funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project is reportedly no longer maintained because of a lack of funding. The available information does not establish the scope or expected duration of the interruption.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project provides reference documentation for Linux system calls and library functions. Maintainer Alejandro Colomar’s work had been supported by sponsorships, but he said the number of sponsors fell from five to three.

**「Impact」** Developers using the project’s documentation for Linux kernel and GNU C library APIs may need to verify details against current implementations if pages stop receiving updates. The extent and duration of the reported interruption are unclear.

**「Discussion」** Commenters debated whether AI can replace documentation work. One reader reported that Claude produced a mix of useful and poorly organized material in a documentation project and needed extensive human guidance.

<details><summary>References</summary>
<ul>
<li><a href="https://runtimewire.com/article/linux-man-pages-maintainer-stops-work-as-sponsors-fall-from-five-to-three">Linux man-pages maintainer stops work as sponsors fall from ...</a></li>
<li><a href="https://man7.org/linux/man-pages/man7/man-pages.7.html">man - pages (7) - Linux manual page</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Documentation`, `#Open Source`, `#Project Funding`, `#AI-Assisted Writing`

---

<a id="item-tech-news-4"></a>
### [FastAPI adds MCP support through FastMCP](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 8.0/10

FastAPI now supports the Model Context Protocol \(MCP\) through FastMCP. A community commenter warned that FastAPI dependencies, including authentication dependencies, do not automatically apply to MCP tools; parameters declared only with Depends\(\) may also be exposed as client-provided arguments.

hackernews · tiangolo · Dec 28, 12:43 · [Discussion](https://news.ycombinator.com/item?id=51086720)

**「Background」** Model Context Protocol \(MCP\) is a standard for connecting AI clients to tools and data exposed by servers. FastMCP is a Python library for building MCP servers and could already be used alongside FastAPI.

**「Community discussion」** One commenter reported that the integration packages FastMCP as a dependency rather than eliminating the need for it, so existing FastMCP users may have little to change. Another suggested using short-lived, tightly scoped credentials for agents instead of long-lived tokens.

**Tags**: `#FastAPI`, `#MCP`, `#AI agents`, `#API security`

---

<a id="item-tech-news-5"></a>
### [China’s first draft AI law submitted for legislative review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China’s first draft artificial intelligence law was submitted for an initial review by the National People’s Congress Standing Committee on December 28. The 81-article draft proposes safety risk controls across the AI lifecycle, tiered and classified governance, and legal liability for failures to meet safety obligations that cause risks or serious consequences. It also addresses AI development, governance and international cooperation; it has not yet been enacted.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** A draft submitted for initial review is a legislative proposal, not an enacted law. Lifecycle risk governance addresses AI risks across stages such as development, deployment and use.

**Tags**: `#AI regulation`, `#China`, `#AI safety`, `#Technology policy`

---

<a id="item-tech-news-6"></a>
### [Cacti flaw allows administrator creation under certain nginx configurations](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti versions 1.2.0 through 1.2.31 reportedly allow unauthenticated attackers to create permanent administrator accounts when nginx forwards requests to PHP-FPM without first checking whether the requested file exists. The vulnerability, tracked as GHSA-qpc4-4j9q-wc9g, has a severity score of 9.8; no fix or CVE number is available yet. Researchers reproduced the issue in a lab, and proof-of-concept code is public, but no attacks have been confirmed.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a network-monitoring tool. In the configuration at issue, nginx forwards PHP requests to PHP-FPM, which executes PHP scripts.

**「What operators can do」** Operators can limit access, configure nginx to check for file existence in PHP locations, or set cgi.fix\_pathinfo=0. They should also review accounts and SNMP strings for signs of unauthorized changes.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>

</ul>
</details>

**Tags**: `#Cacti`, `#security vulnerability`, `#nginx`, `#PHP-FPM`

---

<a id="item-tech-news-7"></a>
### [Anthropic Says Claude Desktop Device-Check Test Is Disabled](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

A reported offline test of Claude Desktop for Windows found that a device-check module called Umber Finch made 153 system queries and produced a report with 136 fields, including hardware identifiers and security settings. According to the source, Anthropic said the test targeted some Claude Desktop accounts to identify account farms and resellers, did not read chat content, and has been turned off. The supplied material does not independently establish that the module was malicious, as the headline alleges.

hackernews · stefan\_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**「Background」** LiteLoaderCC, an unofficial Claude Desktop plugin project, published a report on Umber Finch. The component was packaged as an encrypted file in the app, with Anthropic’s server supplying the decryption key and a list of checks.

**「Community discussion」** One commenter alleged that the encrypted module could be enabled remotely and returned an encrypted report, arguing that this made its behavior difficult to inspect. Other commenters expressed concern about trust and the handling of sensitive data.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes a hidden Claude check that scanned some...</a></li>

</ul>
</details>

**Tags**: `#Claude Desktop`, `#software security`, `#AI providers`, `#software supply chain`

---

<a id="item-tech-news-8"></a>
### [Conference talk examines hacking a Starlink user terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

A conference talk examines hacking a SpaceX Starlink user terminal. The supplied source provides few technical details about the vulnerability or its scope.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The Starlink user terminal, or dish, connects users to the satellite network. SpaceX uses mutual TLS with hardware-backed client credentials to prevent unauthorized devices from connecting.

**「Community discussion」** Commenters reported that SpaceX fixed a vulnerability in the terminal’s TFTP daemon on the same day it was reported. One commenter also claimed that SpaceX paid a $100,000 bounty and worked with two students to harden the rest of the stack; these details are not independently confirmed in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40C3</a></li>

</ul>
</details>

**Tags**: `#Starlink`, `#hardware security`, `#vulnerability disclosure`, `#satellite internet`

---

<a id="item-tech-news-9"></a>
### [PineDrama reaches fifth on US free iPhone app chart](https://www.theinformation.com/articles/bytedance-bets-microdramas-next-global-hit) ⭐️ 7.0/10

ByteDance’s overseas short-drama app PineDrama ranked fifth on Apple’s US free iPhone app chart in late December, according to The Information. Launched in January 2026, it offers free, ad-supported episodes of one to three minutes and supports sign-in with a TikTok account. Sensor Tower estimated that PineDrama had surpassed 100 million cumulative downloads and had about 7 million daily active users by September; it recorded over 14 million downloads in November, ranking third among overseas short-drama apps behind ReelShort and DramaBox.

telegram · zaihuapd · Dec 28, 01:49

**「Background」** Microdramas are serialized stories with episodes typically lasting one to three minutes. PineDrama follows the model of ByteDance’s Chinese app Hongguo, while established overseas competitors have used paywalls.

<details><summary>References</summary>
<ul>
<li><a href="https://chinabizinsider.com/bytedance-upends-global-micro-drama-market-with-ad-supported-app-pinedrama/">ByteDance Disrupts Global Micro- Drama Market | ChinaBiz Insider</a></li>

</ul>
</details>

**Tags**: `#字节跳动`, `#PineDrama`, `#海外短剧`, `#移动应用`, `#广告变现`

---

<a id="item-tech-news-10"></a>
### [Japan Eases Equipment Rules for Driverless Vehicles](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 7.0/10

Japan’s transport ministry has revised vehicle safety rules to exempt eligible automated vehicles without a driver’s seat from requirements for steering wheels, pedals and mirrors, effective December 27. The exemption applies only to vehicles whose manual driving speed does not exceed 6 km/h. An exemption from occupant crash-protection standards applies only to driverless trucks; passenger cars and buses must still meet those standards. The revision also adopts UN Level 3 and Level 4 automated-driving standards requiring safety at least equivalent to a competent and careful human driver, effective January 30, 2027 for new vehicle types and September 1, 2028 for models that remain in production.

telegram · zaihuapd · Dec 28, 02:34

**「Background」** Level 3 automation requires a human driver to take over when requested. Level 4 systems can operate without a driver within defined conditions.

**Tags**: `#自动驾驶`, `#车辆安全`, `#日本`, `#技术监管`

---

<a id="item-tech-news-11"></a>
### [China Reports Trojan Targeting Windows AI Development Environments](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China’s National Computer Virus Emergency Response Center and other organizations report finding a Trojan targeting Windows AI development environments that steals saved login credentials and uses CPU and GPU resources for cryptocurrency mining. They say it disguises itself as a Windows system service, uses delayed execution and anti-debugging techniques, and can run seven mining programs for more than 30 currencies. The reported targets include Claude Code, Cursor IDE, Telegram, Discord and 18 browsers.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** Cryptocurrency mining uses computing resources to perform calculations for potential rewards; unauthorized mining consumes capacity that would otherwise be available to the device’s owner. Saved credentials can allow applications to access user accounts without requiring a fresh login each time.

**「Potential impact」** Affected users could face exposed accounts and financial losses from stolen credentials and unauthorized use of computing resources. The report does not specify how the Trojan spreads, how widespread infections are, or how to detect it.

**Tags**: `#恶意软件`, `#AI 开发安全`, `#凭据窃取`, `#加密货币挖矿`

---

<a id="item-tech-news-12"></a>
### [Three Chinese Banks Plan Cybersecurity Budget Increases for 2027](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

Industrial and Commercial Bank of China, Agricultural Bank of China and China Construction Bank plan to increase their 2027 cybersecurity budgets by roughly 10% to 15%, Reuters reported, citing three people familiar with the matter. The planned spending would target AI-assisted hacking and encryption upgrades, including pilots of quantum-resistant cryptography. One bank plans an increase of about 15%, compared with less than 5% this year.

telegram · zaihuapd · Dec 28, 12:09

**「Background」** Post-quantum cryptography uses algorithms designed to resist attacks by both conventional and future quantum computers. Adopting it can require changes to existing encryption systems.

**「Upgrade costs」** The source reports that switching to quantum-resistant cryptography could cost one major state-owned bank more than 50 million yuan annually, illustrating a potential expense for banks undertaking the transition.

**Tags**: `#网络安全`, `#抗量子密码`, `#人工智能安全`, `#金融科技`, `#中国银行业`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Running MAGI-2 on vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is a 482-billion-parameter diffusion transformer that generates video and stereo audio together, but its mixture-of-experts architecture makes GPU memory and communication major inference constraints. For a ten-second 720p clip, its 40 layers repeatedly process more than 226,000 video tokens alongside audio and text.

**「Solution」** The authors shard expert banks by routing head across GPUs, exchanging activations before expert selection and after local reduction so communication does not grow with the eight experts selected per head. On eight B300s, quantizing FlashInfer’s routed experts from BF16 to NVFP4 reduced peak PyTorch allocation from 173.42 to 89.41 GiB, while generation time changed from 113.36 to 111.58 seconds; each configuration was timed only once. The NVFP4 frames had a mean RGB error of 7.23 on a 0–255 scale against native BF16, and audio quality and lip sync were not scored. The authors also tested approximate Sol-Attn, which summarizes less important video blocks while keeping audio, text and reference blocks dense; on eight H100s it shortened a four-second request from 62.16 to 39.81 seconds even though faster attention caused some weight-prefetch stalls. Separately, repeated dense-BF16 tests on eight B300s reduced mean latency across three ten-second workloads from 131.12 to 120.57 seconds, with exact output matches between the compared builds.

**「Takeaway」** The authors’ results show that expert placement, precision, attention and weight transfers must be considered together: saving memory or accelerating one component can change both output fidelity and the time available to hide communication.

**Tags**: `#mixture-of-experts`, `#distributed inference`, `#diffusion models`, `#quantization`, `#GPU memory offload`

---

<a id="item-tech-blog-2"></a>
### [vLLM Ascend’s Hardware Plugin Architecture](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 8.0/10

rss · vLLM Blog · Dec 28, 00:00

**「Background」** The Ascend team wanted to run vLLM on its neural processing units without maintaining a lagging fork or adding device-specific branches throughout the core. Replacing whole subsystems got the backend out of tree, but optimizing individual operations still risked duplicating shared code or accumulating patches.

**「Solution」** The team describes a split in which vLLM retains its serving and scheduling machinery while a dynamically discovered Python plugin supplies Ascend runtime, kernels, cache layouts, and communication. Finer-grained hooks replace operators at construction time, swap composite layers when fusion needs multiple inputs together, and redirect standalone kernels; one shared attention replacement, for example, eliminated a model-specific vision patch. Separate cache hooks describe hardware-specific data types and heterogeneous page layouts without replacing the core allocator, while static graph capture and replay reduce reliance on external graph toolchains. For new models, the team registers out-of-tree definitions and tracks temporary patches for eventual removal as shared hooks mature. Compatibility checks compare interfaces on upstream pull requests, while NPU CI tests both a pinned vLLM release and a verified upstream main commit; the article does not quantify the resulting performance or stability gains.

**「Takeaway」** The team’s central argument is that carefully placed extension points let hardware backends optimize shared models without inheriting the maintenance burden of a core fork. A remaining challenge is defining data-readiness and synchronization contracts for Model Runner V2 so upstream execution can evolve without breaking the plugin.

**Tags**: `#vLLM`, `#plugin architecture`, `#NPU inference`, `#KV cache`, `#compatibility testing`

---

## Financial News

<a id="item-finance-news-1"></a>
### [AI, oil and interest rates shaped turbulent 2026](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

U.S. markets swung in 2026 as AI stocks fluctuated, war disrupted oil supplies and the Federal Reserve raised interest rates for the first time since 2023, bringing its benchmark rate to 4.00%–4.25%.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** Before September 2026, the Federal Reserve had not raised interest rates since 2023, while inflation remained above its 2% target.

**「Impact」** War-related oil disruptions pushed up fuel costs for U.S. drivers: gasoline averaged $3.35 a gallon on Dec. 24, 50 cents more than a year earlier, according to AAA.

**Tags**: `#Federal Reserve`, `#oil markets`, `#AI stocks`, `#S&amp;P 500`, `#initial public offerings`

---