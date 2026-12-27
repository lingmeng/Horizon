---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

> 从 31 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [SK 海力士提前量产八层 32 GB HBM4E](#item-tech-news-1) ⭐️ 8.0/10
2. [JSON Huang：在 GPU 上解析 JSON 的算法](#item-tech-news-2) ⭐️ 7.0/10
3. [论文报告针对简化版 SHA-512 的新碰撞攻击](#item-tech-news-3) ⭐️ 7.0/10
4. [Asahi Linux 发布 Linux 7.4 进展报告](#item-tech-news-4) ⭐️ 7.0/10
5. [英伟达 AI 芯片所占全球 EUV 产能升至 6%—9%](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 称 AI 证明 BSD 猜想更强形式，尚待验证](#item-tech-news-6) ⭐️ 7.0/10
7. [Google DeepMind 开始为 Gemini 部署密码分析防护](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [为什么企业仍需人类工程师](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [中国前 11 个月工业企业利润同比增长 14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SK 海力士提前量产八层 32 GB HBM4E](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士宣布完成 HBM4E 开发，并比原计划提前启动量产，首批为八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠。该产品采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装。公司称其每引脚速度超过 16 Gbps，能效较 HBM4 提升逾 20%；12 层 48 GB 版本已于 6 月开始送样。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM（高带宽内存）通过垂直堆叠 DRAM 裸片，为 AI 加速器提供高带宽存储。SK 海力士此前已于 6 月开始送样 12 层、48 GB 的 HBM4E 版本。

**标签**: `#HBM4E`, `#SK 海力士`, `#AI 硬件`, `#半导体制造`

---

<a id="item-tech-news-2"></a>
### [JSON Huang：在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

JSON Huang 介绍了一种在 GPU 上解析 JSON 的算法，并展示了并行前缀和与状态机的应用。作者表示，这一系列文章旨在分享算法并展示 pleasant；他正在本地优化解析器，希望在吞吐量和能效上超过 CPU 解析器 simdjson，但所给材料没有提供对比结果。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 解析 JSON 时，需要区分字符串内部的字符和表示文档结构的符号，而这可能取决于此前读到的内容。并行前缀和可以汇总各段数据的状态，帮助 GPU 并行处理这类上下文依赖。

**「社区讨论」** 一位评论者认为，小文档可能无法抵消 GPU 处理的开销，因此希望看到考虑数据传输成本后的大文件和批量处理基准，尤其是在结果留在 GPU 上的情况下。另一位评论者分享称，StringZilla v6 候选版本已有 SIMD CPU 和 NVIDIA、AMD、Apple GPU 后端，但未提供与本文算法的直接比较。

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance benchmarking`

---

<a id="item-tech-news-3"></a>
### [论文报告针对简化版 SHA-512 的新碰撞攻击](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇论文报告了针对减少轮数的 SHA-512 的碰撞攻击。完整的 SHA-512 有 80 轮，报道未称该攻击攻破了完整算法。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是 NIST SHA-2 系列中的哈希算法，完整版本包含 80 步。哈希碰撞指两个不同的输入产生相同的哈希值。

**「社区讨论」** 一位评论者称，38 步 SHA-512 的碰撞攻击已变得可行；另一位则指出，此前已有针对 57 轮 SHA-512 的攻击。现有材料不足以判断这些攻击在条件和成本上是否可以直接比较。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>

</ul>
</details>

**标签**: `#SHA-512`, `#cryptography`, `#hash functions`, `#security research`

---

<a id="item-tech-news-4"></a>
### [Asahi Linux 发布 Linux 7.4 进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布了一份标题涉及 Linux 7.4 的进展报告，该项目致力于在 Apple 芯片设备上运行 Linux。由于未提供报告正文，目前无法确认其中介绍了哪些具体进展或功能。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 致力于让 Linux 在搭载 Apple 芯片的设备上运行。项目持续向 Linux 内核邮件列表提交补丁，推动代码进入上游内核。

**「社区讨论」** 评论者称赞报告对 Apple 触控板及采样率相关逆向工程的详细介绍。一位用户表示，在 Touch ID 获得支持之前会暂缓安装，并担心届时 M1 Pro 的支持状态可能发生变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7.4 - Asahi Linux</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple silicon`, `#Linux kernel`, `#Hardware reverse engineering`

---

<a id="item-tech-news-5"></a>
### [英伟达 AI 芯片所占全球 EUV 产能升至 6%—9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 估计，英伟达 AI 芯片占用全球极紫外（EUV）光刻产能的 6%—9%，高于 2023 年的 1%。现有材料未提供估算方法，无法评估这一数字的精确度。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极紫外光刻（EUV）是一种利用极紫外光在硅晶圆上制作精细电路的工艺，用于先进芯片的量产。

**标签**: `#AI hardware`, `#semiconductor manufacturing`, `#EUV lithography`, `#Nvidia`

---

<a id="item-tech-news-6"></a>
### [OpenAI 称 AI 证明 BSD 猜想更强形式，尚待验证](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI 称，其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，并将结果发布在 GitHub 上；此前六天，该公司曾提出较弱形式的证明。两份证明均有待独立审查和验证。报道称，该模型在过程中提出了两个新数学理论，其中一个理论有四篇配套长文；伦敦数学教授 Abhishek Saha 认为，这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想研究椭圆曲线的有理数解与相关 L 函数在特定点的行为之间的联系，是七大千禧年大奖难题之一。OpenAI 此前于 12 月 19 日提出了该猜想较弱形式的证明，仍待独立验证。

**标签**: `#人工智能`, `#数学研究`, `#BSD 猜想`, `#OpenAI`

---

<a id="item-tech-news-7"></a>
### [Google DeepMind 开始为 Gemini 部署密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 表示，已开始为最新 Gemini 模型 Carbon 和 Neon 部署密码分析防护，并计划更新生成式 AI 禁止使用政策，禁止使用模型削弱广泛使用的加密方案。公司预计防护只会影响极少数特定请求，并称代码向后量子加密迁移、安全审查、教学和数学证明生成仍属允许用途。DeepMind 也承认防护可能误拒请求，正在改进以减少误报。

telegram · zaihuapd · 12月27日 16:20

**「背景」** 密码分析研究如何破解或削弱密码方案；后量子密码则是为抵御量子计算攻击而设计的密码算法。

**标签**: `#Google DeepMind`, `#Gemini`, `#AI 安全`, `#密码分析`, `#后量子加密`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [为什么企业仍需人类工程师](https://seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers/) ⭐️ 5.0/10

rss · Sean Goedecke · 12月27日 00:00

**「背景」** 随着编码智能体能力增强，技术管理者可能考虑用它们取代工程师，但作者认为时机尚未成熟。演示程序通常没有持久数据、客户冲突、合规要求和长期维护负担，因此不能代表生产软件面临的挑战。

**「方案」** 作者称，工程师仍在纠正智能体的架构错误、使其工作符合公司方向，并凭专业判断筛掉看似合理的坏主意；缺少这些干预，模型的奇怪决策可能不断累积。他也承认，目前无人知道智能体能否独立维护多年历史的产品，或者通过重写系统并迁移既有数据来摆脱维护困境；相比之下，人类团队已有长期维护商业软件的先例。作者主要依据自己引导编码智能体的工作经验，并指出，在他看来，即使拥有领先模型和大量智能体的 Anthropic 与 OpenAI 仍在积极招聘工程师。

**「启示」** 作者认为，当下更有效的是人类与模型协作，而不是完全替代；不过，这一判断并不排除企业未来需要更少工程师的可能。

**标签**: `#AI coding agents`, `#software engineering`, `#technical management`, `#software maintenance`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 个月工业企业利润同比增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局数据显示，2026 年前 11 个月，中国工业企业利润同比增长 14.8%，其中电子设备制造商利润同比增长 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 此前，据新华社报道，2026 年前 8 个月电子行业利润同比增长 1.1 倍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.sina.cn/znl/2026-09-28/detail-initkhxe2958841.d.html?vt=4">news.sina.cn/znl/ 2026 -09-28/detail-initkhxe2958841.d.html?vt=4</a></li>

</ul>
</details>

**标签**: `#中国经济`, `#工业企业利润`, `#电子设备制造`, `#国家统计局`

---