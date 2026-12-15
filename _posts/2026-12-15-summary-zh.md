---
layout: default
title: "Horizon Summary: 2026-12-15 (ZH)"
date: 2026-12-15
lang: zh
---

> 从 35 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [研究人员公开 iOS 零日漏洞](#item-tech-news-1) ⭐️ 7.0/10
2. [OpenPilot 1.0 引发驾驶辅助安全讨论](#item-tech-news-2) ⭐️ 7.0/10
3. [Go 博客谈 LLM 时代的代码贡献责任](#item-tech-news-3) ⭐️ 7.0/10
4. [欧盟成员国支持特斯拉 TAD 型式认证提案](#item-tech-news-4) ⭐️ 7.0/10
5. [Mysk 称 iOS 27.3 私人中继再次泄露 IP](#item-tech-news-5) ⭐️ 7.0/10
6. [Windows Insider 预览版将停止支持传统 BIOS](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [用物理上限诊断 vLLM 的伪通信瓶颈](#item-tech-blog-1) ⭐️ 9.0/10

**财经新闻**
1. [中国 11 月经济数据低于预期](#item-finance-news-1) ⭐️ 8.0/10
2. [纽约联储行长预计 2027 年可能进一步加息](#item-finance-news-2) ⭐️ 7.0/10
3. [美国 24 州起诉挑战预测市场新规](#item-finance-news-3) ⭐️ 7.0/10
4. [俄罗斯将对 Telegram 和 YouTube 广告实施罚款](#item-finance-news-4) ⭐️ 7.0/10
5. [深圳发布电动自行车管理新规](#item-finance-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究人员公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

一名研究人员公开了一个 iOS 零日漏洞。根据评论中引述的研究人员说明，他约五个月前向苹果报告了该漏洞，但报告状态一直没有进展，原定于 2026 年秋季修复的预估也消失了。现有材料未说明漏洞的影响范围、受影响版本或利用条件。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景」** iOS 应用沙箱用于隔离应用及其私有数据，限制其他应用访问；沙箱逃逸漏洞可能突破这一隔离。

**「社区讨论」** 评论者批评苹果处理漏洞报告的速度，也有人认为研究人员在公开前应再次通知苹果并给出截止日期，以减少公众面临的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd0g flaw lets malicious iPhone apps escape Apple sandbox</a></li>

</ul>
</details>

**标签**: `#iOS`, `#zero-day`, `#security disclosure`, `#Apple`

---

<a id="item-tech-news-2"></a>
### [OpenPilot 1.0 引发驾驶辅助安全讨论](https://blog.comma.ai/openpilot1.0/) ⭐️ 7.0/10

OpenPilot 1.0 引发了关于端到端驾驶模型和驾驶辅助安全性的讨论。由于未提供发布正文，目前无法确认 1.0 的具体功能、兼容车型或可用情况。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** openpilot 是 comma.ai 开发的驾驶辅助系统，其 0.1 alpha 版本约在 1.0 发布十年前推出。端到端驾驶模型通过驾驶数据学习从感知输入到车辆控制的映射。

**「安全注意事项」** 美国监管机构正在调查五起涉及使用 comma.ai 设备的车辆撞上慢行或静止车辆的事故；使用者应留意此类路况，并随时准备接管。调查本身并不表明 OpenPilot 1.0 导致了这些事故。

**「社区讨论」** 一位用户表示，Comma 设备改善了走走停停的高速通勤体验；另有评论者对系统的安全性表示担忧。一位评论者引用了“1000 万分钟人类驾驶数据”的说法，并质疑这些数据是否足以覆盖罕见驾驶场景；这一数据量在所提供的材料中无法核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://arstechnica.com/cars/2026/09/aftermarket-driver-assist-under-federal-probe-following-fatal-crashes/">Aftermarket driver assist under federal probe following fatal crashes</a></li>

</ul>
</details>

**标签**: `#driver assistance`, `#machine learning`, `#autonomous driving`, `#safety`

---

<a id="item-tech-news-3"></a>
### [Go 博客谈 LLM 时代的代码贡献责任](https://go.dev/blog/llm-era) ⭐️ 7.0/10

Go 官方博客讨论了使用大语言模型辅助编写代码时的贡献者责任。文章强调，贡献者应当审查并对自己提交的代码负责，而不是把这项责任转嫁给维护者。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** Go 是开源编程语言，其项目贡献包括代码和文档，贡献内容须符合 Go 项目的标准。

**「社区讨论」** 一位评论者认为，禁止使用 LLM 难以执行，要求作者在代码审查中解释并捍卫每一行代码更现实。另一位评论者提到，团队也在讨论是否允许 LLM 生成提交信息和 PR 描述。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>

</ul>
</details>

**标签**: `#Go`, `#LLM-assisted coding`, `#open-source maintenance`, `#code review`

---

<a id="item-tech-news-4"></a>
### [欧盟成员国支持特斯拉 TAD 型式认证提案](https://x.com/teslaeurope/status/2132784551839637855) ⭐️ 7.0/10

12 月 15 日，欧盟成员国投票支持一项提案，授权荷兰向特斯拉 TAD 辅助驾驶系统授予欧盟型式认证。TAD 是特斯拉原 FSD 监督版在欧洲的更名版本。特斯拉称，将在欧盟委员会正式公布审批决定后启动推广；具体生效时间、覆盖国家及各项功能的使用条件尚未公布。

telegram · zaihuapd · 12月15日 12:56

**「背景」** TAD 是特斯拉原 FSD 监督版在欧洲使用的新名称，属于驾驶辅助系统。根据荷兰车辆管理局的说明，欧盟型式认证可在所有欧盟成员国有效，为相关技术跨国投放提供监管依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rdw.nl/en/news/2026/rdw-explanation-of-european-type-approval-for-tesla-assisted-driving">RDW explanation of European type approval for Tesla Assisted ...</a></li>

</ul>
</details>

**标签**: `#Tesla`, `#driver assistance`, `#EU regulation`, `#autonomous vehicles`

---

<a id="item-tech-news-5"></a>
### [Mysk 称 iOS 27.3 私人中继再次泄露 IP](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

安全研究团队 Mysk 报告称，iOS 27.3 可能使 WebTransport 连接绕过 iCloud 私人中继，直接连接并暴露用户 IP 地址，让此前修复过的问题重现。相关改动原本旨在让 WebTransport 遵循代理配置，并在代理服务器不兼容时让连接失败，而非绕过代理。Mysk 推测，部分原修复代码未进入处理代理改动的分支。目前尚不清楚问题的影响范围或是否有可用修复。

telegram · zaihuapd · 12月15日 13:39

**「背景」** iCloud 私人中继旨在通过中继保护用户的 IP 地址；WebTransport 则是一种网页与服务器通信的技术。据研究人员称，苹果曾在 iOS 26.6.1 中修复 WebTransport 绕过私人中继的问题，保护措施在 iOS 27.2.1 中仍然有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cyberinsider.com/ios-27-3-icloud-private-relay-ip-leak/">iOS 27.3 reintroduces IP address leak in iCloud Private Relay</a></li>

</ul>
</details>

**标签**: `#iOS`, `#iCloud Private Relay`, `#WebTransport`, `#privacy`, `#security regressions`

---

<a id="item-tech-news-6"></a>
### [Windows Insider 预览版将停止支持传统 BIOS](https://blogs.windows.com/windows-insider/2026/12/14/announcing-new-builds-for-11-december-2026/) ⭐️ 7.0/10

微软宣布，自 2027 年 1 月初起，新发布的 Windows Insider 预览版将仅支持 UEFI 固件。使用传统 BIOS 的设备及第一代 Hyper-V 虚拟机将不再收到新版推送，也无法启动新版；已正式发布的 Windows 版本不受影响。

telegram · zaihuapd · 12月15日 16:18

**「背景」** BIOS 和 UEFI 是计算机启动时初始化硬件并引导操作系统的两种固件方式。Hyper-V 第一代虚拟机使用传统 BIOS，第二代虚拟机使用 UEFI。

**「影响」** 要继续测试新版预览版，用户需要使用以 UEFI 启动的设备或第二代 Hyper-V 虚拟机。

**标签**: `#Windows Insider`, `#UEFI`, `#传统 BIOS`, `#Hyper-V`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [用物理上限诊断 vLLM 的伪通信瓶颈](https://vllm.ai/blog/2026-12-15-when-the-trace-blamed-all-reduce) ⭐️ 9.0/10

rss · vLLM Blog · 12月15日 00:00

**「背景」** AMD 工程师在八张 MI355X 上运行 gpt-oss-120b 时，发现 TP8 张量并行的性能分析轨迹似乎显示 all-reduce 集体通信占去了近一半预填充时间，因而几乎着手重写通信实现。

**「方案」** 但按数据量和带宽估算，39 MB 传输只需约 0.16–0.26 毫秒，远小于观测到的 7.81 毫秒跨 GPU 等待，说明通信范围中的大部分时间并非数据传输。重复实验和逐 GPU 时间线显示，HIP 图捕获未覆盖部分执行形态，加上 CPU 资源争用，会造成 130–160 毫秒的主机侧停顿，让先到的 GPU 在集合操作中等待。团队改用部分 AITER 内核并扩大图捕获范围；其中内核路径更换后，样本中的跨 GPU 到达时间差从 7.81 毫秒降至 0.017 毫秒，这不是端到端吞吐提升。重新分析后，真正突出的 GPU 瓶颈是 W4A8 混合专家模型的分组矩阵乘法：解码受内存带宽约束，预填充则有计算优化空间。团队按形态调优内核，并依据并行度选择数据布局；在重新调优后的 28 组 TP4/TP8 对比中，普通步进布局赢得 23 组。AMD 报告，在可与此前 InferenceX 基线比较的 32 组配置上，组合优化使解码密集型和预填充密集型吞吐的几何平均值分别提升 63% 和 48%；结果限于其测试的模型、硬件和负载。

**「启示」** 作者认为，性能轨迹只能说明时间记在何处，物理上限和受控实验才能检验原因；排除伪瓶颈后还必须重新分析，才能找到下一处真正值得优化的工作。

**标签**: `#GPU profiling`, `#roofline analysis`, `#tensor parallelism`, `#vLLM`, `#mixture-of-experts`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国 11 月经济数据低于预期](https://www.cnbc.com/2026/12/15/china-economy-retail-sales-november.html) ⭐️ 8.0/10

中国 11 月经济数据低于预期，2026 年前 11 个月固定资产投资同比下降 8.9%，降幅超过 LSEG 调查中经济学家预测的 8.3%。

rss · CNBC Finance · 12月15日 03:30

**「背景」** 固定资产投资包括房地产等长期资产的投入；今年前 11 个月，房地产投资同比下降 22.1%。

**标签**: `#China economy`, `#economic indicators`, `#fixed-asset investment`, `#retail sales`, `#real estate`

---

<a id="item-finance-news-2"></a>
### [纽约联储行长预计 2027 年可能进一步加息](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 7.0/10

纽约联储行长威廉姆斯预计，美联储 2027 年可能需要进一步加息，并称人工智能热潮带来的价格压力已成为持续的通胀推手。

rss · CNBC Finance · 12月15日 20:34

**「背景」** 不到一周前，美联储将基准利率上调 0.25 个百分点至 4%—4.25%区间。

**标签**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#artificial intelligence`

---

<a id="item-finance-news-3"></a>
### [美国 24 州起诉挑战预测市场新规](https://www.cnbc.com/2026/12/14/24-states-challenge-cftcs-prediction-market-rule.html) ⭐️ 7.0/10

美国 24 州组成的跨党派联盟起诉商品期货交易委员会（CFTC），要求撤销其预测市场新规，称该规则侵犯了各州监管赌博的权力。另据报道，马萨诸塞州最高法院维持了一项初步禁令，可能阻止 Kalshi 在该州提供体育赛事合约。

rss · CNBC Finance · 12月15日 00:06

**「背景」** 预测市场允许用户通过合约对赛事等事件的结果下注；各州认为这类体育合约属于博彩，而 CFTC 及平台认为它们属于应由联邦监管的衍生品。

**标签**: `#prediction markets`, `#CFTC`, `#sports betting`, `#regulatory litigation`

---

<a id="item-finance-news-4"></a>
### [俄罗斯将对 Telegram 和 YouTube 广告实施罚款](https://www.kommersant.ru/doc/9184082) ⭐️ 7.0/10

俄罗斯联邦反垄断局称，Telegram 和 YouTube 广告禁令的过渡期将于 2026 年 12 月 31 日结束，自 2027 年 1 月 1 日起，在这两个平台投放广告将面临罚款。

telegram · zaihuapd · 12月15日 07:46

**「背景」** 俄罗斯联邦反垄断局今年 3 月表示，修订后的《广告法》禁止在访问受限的平台投放广告，但暂缓罚款至年底。

**「影响」** 除广告主外，负责发布广告的主体也可能因违规面临罚款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rbc.ru/technology_and_media/14/12/2026/6b1fea1529745e22ae330a75">Штрафы за рекламу в Telegram и YouTube с 2027 года: какая...</a></li>

</ul>
</details>

**标签**: `#俄罗斯`, `#广告监管`, `#Telegram`, `#YouTube`

---

<a id="item-finance-news-5"></a>
### [深圳发布电动自行车管理新规](https://www.sz.gov.cn/cn/xxgk/zfxxgj/zcfg/content/post_13112454.html) ⭐️ 7.0/10

深圳市政府发布电动自行车管理新规，自 2027 年 1 月 15 日起施行：号牌自登记之日起有效 5 年，符合国家强制性标准的车辆可申请延期，每次延长 2 年，并非 5 年后强制报废。个人非法加装、改装车辆将被处以 500 元至 5000 元罚款。

telegram · zaihuapd · 12月15日 11:21

**「背景」** 号牌有效期为 5 年不等于车辆须在 5 年后报废：符合强制性国家标准的车辆可在到期前 90 日内申请延期，每次延长 2 年；现有车辆号牌有效期的具体起算时间尚待公布。

**标签**: `#深圳`, `#电动自行车`, `#地方监管`, `#交通管理`, `#充电设施`

---