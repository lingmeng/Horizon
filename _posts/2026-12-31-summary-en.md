---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 34 items, 13 important content pieces were selected

---

**Technology News**
1. [Ladybird browser becomes available for Windows](#item-tech-news-1) ⭐️ 7.0/10
2. [Terminal Fingerprinting Beyond TERM=xterm-256color](#item-tech-news-2) ⭐️ 7.0/10
3. [California Customers to Gain Right to Human Support](#item-tech-news-3) ⭐️ 7.0/10
4. [glibc flaw reportedly enables local root access through language settings](#item-tech-news-4) ⭐️ 7.0/10
5. [Alibaba Releases Qwen-Audio-4 Speech Models](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen releases Qwen-Image-3.5 for generation and editing](#item-tech-news-6) ⭐️ 7.0/10
7. [Xiaomi unveils Robotics-2 embodied model](#item-tech-news-7) ⭐️ 7.0/10
8. [China’s First Mandatory L2 Driving Assistance Standard Takes Effect](#item-tech-news-8) ⭐️ 7.0/10
9. [Greece to restrict social media use for children under 15](#item-tech-news-9) ⭐️ 7.0/10
10. [SpaceX reportedly halted Grok training using Anthropic models](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Fed officials expect further rate increases](#item-finance-news-1) ⭐️ 8.0/10
2. [Oracle reportedly plans Broadcom financing for OpenAI chips](#item-finance-news-2) ⭐️ 7.0/10
3. [China sets rules for food delivery subsidies](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ladybird browser becomes available for Windows](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird, a browser built on an independent engine, is now available for Windows. The supplied material does not specify system requirements or release features.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independent browser built from scratch rather than on Chromium. Before the Windows release, it was already available on macOS and Linux.

**「Developer experiences」** One developer reported using Ladybird as a rendering backend in the tgk terminal graphics framework and praised its embedding APIs and small runtime. Another commenter said some canvas-heavy sites and a WebAssembly musical instrument ran slower than Chrome in their macOS tests.

**Tags**: `#Ladybird`, `#Web browsers`, `#Browser engines`, `#Windows`

---

<a id="item-tech-news-2"></a>
### [Terminal Fingerprinting Beyond TERM=xterm-256color](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A video explores what information terminal emulators may reveal when they receive carefully crafted escape sequences. The supplied material provides limited detail about the demonstrations.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal escape sequences are control codes that can change a terminal’s behavior or request a response. They have a history of security issues, including keyboard-remapping attacks and command injection through window-title responses; HD Moore documented the latter in a 2003 paper.

**「Community discussion」** Commenter jquast said terminals can be identified by differences in Unicode character-width measurements and cursor-position response timing. Another commenter argued that automatic detection using heuristics can be unreliable and intrusive, suggesting that users should instead be asked what output they want.

<details><summary>References</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/playlist">Playlist for &quot;40C3: Model Citizens&quot; - media.ccc.de</a></li>

</ul>
</details>

**Tags**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#escape sequences`

---

<a id="item-tech-news-3"></a>
### [California Customers to Gain Right to Human Support](https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/) ⭐️ 7.0/10

A Washington Post report says California customers will soon gain a right to speak with a human when seeking customer support. The supplied material does not establish when the requirement takes effect or which businesses and services it covers.

hackernews · cainxinth · Dec 30, 14:15 · [Discussion](https://news.ycombinator.com/item?id=51119124)

**「Background」** California’s AB 1609, the Right to Human Customer Service Act, also requires covered large businesses to disclose their customer-service chatbots.

**「Community discussion」** One commenter described being unable to resolve a recycled phone number’s link to an existing neobank account through automated email support. Others argued that support quality matters more than whether the agent is human or AI, and questioned whether a scripted human agent could resolve problems any better.

<details><summary>References</summary>
<ul>
<li><a href="https://ethiquettes.ai/ai-laws/california-ab-1609-human-customer-service/">California AB 1609: Right to Human Customer Service Act</a></li>

</ul>
</details>

**Tags**: `#AI customer support`, `#technology regulation`, `#California`, `#customer service`

---

<a id="item-tech-news-4"></a>
### [glibc flaw reportedly enables local root access through language settings](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 7.0/10

A post claims that Wakefield’s AI agent found a 26-year-old glibc flaw that lets local users gain root access by changing language settings. It attributes the issue to UTF-7 error messages and claims the agent obtained root on Ubuntu, Debian, and Fedora. The post says a fix was released on December 8, but provides no CVE or affected version information.

telegram · zaihuapd · Dec 30, 05:37

**「Background」** glibc is a core library used by Linux programs, including for language and character-encoding settings. Some programs run with elevated privileges through setuid, making flaws in the library a potential route for local privilege escalation.

**「Impact」** Linux administrators should check their distribution’s security advisories and apply relevant glibc updates; the report does not establish which versions are affected or whether a fix is available for each distribution.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#glibc`, `#privilege escalation`, `#security vulnerabilities`

---

<a id="item-tech-news-5"></a>
### [Alibaba Releases Qwen-Audio-4 Speech Models](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

Alibaba released the Qwen-Audio-4 family of Live, text-to-speech \(TTS\), and speech recognition models, with APIs available through the Qwen AI platform. The company says its TTS model supports 138 languages and 24 dialects, has a 2.16% Chinese error rate, and ranks first in both speech synthesis and voice cloning on the Artificial Analysis leaderboard. Live API pricing starts at 0.18 yuan per minute. Alibaba says some model post-training was completed on its T-Head Zhenwu 810 chip.

telegram · zaihuapd · Dec 30, 07:04

**「How the rankings work」** Artificial Analysis ranks text-to-speech models using Elo ratings derived from blind listener comparisons of naturalness. Its voice-cloning leaderboard also uses blind comparisons, assessing voice fidelity, response quality and overall preference.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice">Text to Speech Leaderboard - Top AI Speech Models ...</a></li>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice">Controlled Voice Leaderboard - Top AI Voice Cloning Models ...</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#speech models`, `#text-to-speech`, `#speech recognition`, `#AI APIs`

---

<a id="item-tech-news-6"></a>
### [Qwen releases Qwen-Image-3.5 for generation and editing](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen released Qwen-Image-3.5, an image generation and editing model supporting text-to-image, image-to-image and multi-turn editing. It can reference up to 10 images, produce transparent RGBA images natively and render text in dozens of languages. Qwen claims the model maintains pixel-level consistency after more than 100 editing rounds; no independent benchmark is provided. Input images cost $0.008 each at both 1K and 2K, while outputs cost $0.012 per 1K image or $0.024 per 2K image.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** RGBA images add an alpha channel to red, green and blue color channels, allowing pixels to be fully or partially transparent. This makes it possible to place an image over another background without first removing a solid backdrop.

**Tags**: `#Qwen`, `#图像生成`, `#图像编辑`, `#多模态模型`, `#API 定价`

---

<a id="item-tech-news-7"></a>
### [Xiaomi unveils Robotics-2 embodied model](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi has unveiled Xiaomi-Robotics-2, an embodied AI model that it says powered two robots folding 3,294 material boxes during 20 hours of continuous autonomous work at a Xiaomi car factory. The company reports average task progress of 78.1% and a 54.2% success rate across 48 open tasks, and says the model matched its predecessor’s performance using one-fifth of the fine-tuning data. Xiaomi plans to open-source the model and offer an API, but the source gives no availability date; the performance claims lack methodological detail and independent verification.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Embodied AI models help robots perceive their surroundings and select physical actions to carry out tasks.

**Tags**: `#具身智能`, `#机器人`, `#工业自动化`, `#模型开源`

---

<a id="item-tech-news-8"></a>
### [China’s First Mandatory L2 Driving Assistance Standard Takes Effect](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China’s first mandatory national standard for L2 combined driving assistance systems, GB 47955—2026, takes effect on January 1, 2027. It defines three functional categories: basic single-lane assistance, basic multi-lane assistance and navigation-assisted driving. The standard covers driver-state monitoring, human-machine interaction, responsibility boundaries and data recording; test scenarios include construction zones and roundabouts.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** Level 2 driver assistance can control both steering and speed, but the human driver must remain engaged and supervise the system.

**Tags**: `#辅助驾驶`, `#汽车安全`, `#国家标准`, `#智能网联汽车`

---

<a id="item-tech-news-9"></a>
### [Greece to restrict social media use for children under 15](https://thenextweb.com/news/greece-social-media-ban-under-15-starts-1-january) ⭐️ 7.0/10

Greece will prohibit children under 15 from using social media starting January 1, 2027, in what the report calls the EU’s first nationwide ban of its kind. The law covers Facebook, Instagram, TikTok and LinkedIn, while only the social features of YouTube and Snapchat are restricted. The report says eligibility is based on birth year: children born in 2012 can still use the services, while those born in 2013 must wait until January 1, 2028. Meta and TikTok have pledged to disable underage accounts, and platforms that violate the law face fines of up to 6% of global annual sales.

telegram · zaihuapd · Dec 30, 15:23

**「Background」** Prime Minister Kyriakos Mitsotakis had previously announced plans to restrict social media access for children under 15. According to the source, Greece passed the law in October.

<details><summary>References</summary>
<ul>
<li><a href="https://www.globalbankingandfinance.com/factbox-from-australia-europe-countries-move-curb-childrens/">Countries Move to Curb Children&#x27;s Social Media Access</a></li>

</ul>
</details>

**Tags**: `#社交媒体`, `#未成年人保护`, `#科技监管`, `#希腊`, `#平台合规`

---

<a id="item-tech-news-10"></a>
### [SpaceX reportedly halted Grok training using Anthropic models](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

SpaceX engineers secretly used Anthropic AI models to train the Grok chatbot, according to people familiar with the matter cited by The New York Times. After Anthropic executives objected, SpaceX reportedly cut employees’ access to the models and halted a Grok training project involving hundreds of employees; Tesla engineers’ access was also cut around the same time. Tesla’s access and that of some SpaceX engineers were restored days later, but SpaceX engineers involved in Grok training remained permanently barred, the report said.

telegram · zaihuapd · Dec 30, 15:59

**「Background」** One way to train an AI model is to use examples generated by another model. The report does not specify how Anthropic’s models were used in Grok’s training.

**Tags**: `#Anthropic`, `#Grok`, `#SpaceX`, `#AI 模型训练`, `#科技行业`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed officials expect further rate increases](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

Minutes from the Federal Reserve’s December meeting show that almost all officials expected further interest rate increases, with some open to larger moves if inflation failed to make convincing progress toward the Fed’s 2% target.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** At the meeting, officials unanimously raised the Fed’s key overnight borrowing rate by a quarter of a percentage point to a range of 4% to 4.25%.

**Tags**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#monetary policy`

---

<a id="item-finance-news-2"></a>
### [Oracle reportedly plans Broadcom financing for OpenAI chips](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

Oracle has arranged to borrow up to $15.7 billion from Broadcom to buy OpenAI’s custom chips, which it could then lease to OpenAI, The Information reported, citing two people familiar with the matter. Regulatory filings disclosed matching terms but did not identify the companies’ counterparties or the chips.

telegram · zaihuapd · Dec 30, 07:31

**「Background」** Broadcom helped design the chips with OpenAI, according to The Information; the companies’ regulatory filings did not name each other or the chips.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/article/broadcom-not-nvidia-is-financing-oracles-157-billion-ai-chip-deal-report-125958447.html?fr=sycsrp_catchall">Broadcom, not Nvidia, is financing Oracle&#x27;s $15.7 billion AI ...</a></li>

</ul>
</details>

**Tags**: `#甲骨文`, `#博通`, `#OpenAI`, `#芯片融资`

---

<a id="item-finance-news-3"></a>
### [China sets rules for food delivery subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

China’s market regulator issued rules barring food delivery platforms from forcing merchants to join subsidy programs or requiring merchants and couriers to bear subsidy costs. Platforms must also disclose subsidy rules at least seven days in advance.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** China’s market regulator released a draft of the rules for public consultation in June 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://paper.people.com.cn/rmrb/pc/content/202606/18/content_30163765.html">我国将 规 范 外 卖 平 台 补 贴 行 为</a></li>

</ul>
</details>

**Tags**: `#平台监管`, `#外卖行业`, `#补贴政策`, `#反不正当竞争`

---