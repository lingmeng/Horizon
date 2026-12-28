---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 37 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布，包含安全相关修复](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库据报遭入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux man-pages 据报因资金不足停止维护](#item-tech-news-3) ⭐️ 8.0/10
4. [FastAPI 通过 FastMCP 支持 MCP](#item-tech-news-4) ⭐️ 8.0/10
5. [中国首部人工智能法草案提请初次审议](#item-tech-news-5) ⭐️ 8.0/10
6. [Cacti 严重漏洞可在特定配置下免登录创建管理员](#item-tech-news-6) ⭐️ 8.0/10
7. [Claude Desktop 设备检查测试引发争议](#item-tech-news-7) ⭐️ 7.0/10
8. [会议演讲探讨 Starlink 用户终端安全](#item-tech-news-8) ⭐️ 7.0/10
9. [PineDrama 进入美国免费 iPhone 应用榜前五](#item-tech-news-9) ⭐️ 7.0/10
10. [日本放宽无驾驶座自动驾驶车设备要求](#item-tech-news-10) ⭐️ 7.0/10
11. [中国发现针对 Windows AI 开发环境的木马](#item-tech-news-11) ⭐️ 7.0/10
12. [三家国有大行计划提高 2027 年网络安全预算](#item-tech-news-12) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 的 MAGI-2 分布式推理](#item-tech-blog-1) ⭐️ 9.0/10
2. [vLLM Ascend 的硬件插件架构](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [2026 年市场回顾：AI 股震荡与美联储加息](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布，包含安全相关修复](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 发布说明称，该版本包含数量空前的漏洞修复，其中一些具有安全影响；从 10.6 到 10.7 的两个半月内，提交的变更数量超过了 2025 年全年。项目还称此版本是对经典密码学不确定性的初步回应，特别提到了有限域密码学和 256 位素数域椭圆曲线密码学；但现有摘录未说明具体改动。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是 SSH 协议的开源实现，常用于加密远程登录和文件传输。SSH 使用公钥密码技术协商连接密钥并验证身份。

**「社区讨论」** 一位评论者支持放弃这一层的压缩，认为压缩违反了关注点分离原则，并可能带来密码学风险；但现有发布说明摘录不足以确认压缩功能的具体变化。

**标签**: `#OpenSSH`, `#security updates`, `#cryptography`, `#software releases`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库据报遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据报道，Ansible 官方仓库 Ansible Galaxy 遭到入侵，但现有材料未说明受影响范围或具体手法。社区建议核验自 12 月 7 日以来直接从该仓库或通过镜像、缓存下载的 collections 的完整性。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 的官方内容仓库，提供将模块、插件和角色等自动化内容打包的集合（collections）。用户可以直接从 Galaxy 获取集合，也可以通过镜像或缓存获取。

**「用户应核查下载内容」** 使用 Ansible Galaxy 的组织应核查自 12 月 7 日起下载的 collections 的完整性，包括通过镜像或缓存获取的内容，并在再次运行前完成验证。目前受影响范围尚不清楚。

**「社区讨论」** 评论者 andreashaerter 分享了 Ansible 论坛上的交叉帖，介绍如何检查已安装的 collections 和 roles 的版本、路径、来源及安装日期。

<details><summary>参考链接</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li><a href="https://www.codewithkarani.com/blog/ansible-galaxy-breach-offline-check-collections-since-7-december">Ansible Galaxy breach: registry offline, check collections ...</a></li>

</ul>
</details>

**标签**: `#Ansible`, `#Supply Chain Security`, `#Open Source`, `#Infrastructure Automation`

---

<a id="item-tech-news-3"></a>
### [Linux man-pages 据报因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据报道，Linux man-pages 项目因缺乏资金而不再得到维护。该项目为开发者和系统管理员提供 Linux 手册页文档；现有材料未说明维护中断的范围或持续时间。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目提供 Linux 系统接口的手册，例如 epoll 的使用说明。维护者 Alejandro Colomar 此前依靠赞助支持这项工作；相关报道指赞助方已从五家减少至三家。

**「对开发者的影响」** Linux man-pages 项目记录了内核和 GNU C 库提供的用户空间接口。如果维护中断持续，相关手册可能无法及时反映接口变化；开发者查阅时应留意文档与所用软件版本是否一致。

**「社区讨论」** 有评论者担忧文档工程师岗位受到 AI 和裁员影响。另一位评论者分享称，使用 Claude 编写文档时，产出混杂有用和错误内容，仍需要大量人工指导才能满足读者需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://runtimewire.com/article/linux-man-pages-maintainer-stops-work-as-sponsors-fall-from-five-to-three">Linux man-pages maintainer stops work as sponsors fall from ...</a></li>
<li><a href="https://man7.org/linux/man-pages/man7/man-pages.7.html">man - pages (7) - Linux manual page</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Documentation`, `#Open Source`, `#Project Funding`, `#AI-Assisted Writing`

---

<a id="item-tech-news-4"></a>
### [FastAPI 通过 FastMCP 支持 MCP](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 8.0/10

FastAPI 现已支持 MCP，相关功能由 FastMCP 提供。现有材料未说明支持的版本、安装条件或具体配置方式。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「背景」** MCP（模型上下文协议）是一种客户端—服务器协议，可让 AI 应用调用服务器提供的工具。FastMCP 可以将 FastAPI 接口暴露为 MCP 工具。

**「社区讨论」** 一位评论者提醒，FastAPI 的依赖项（包括身份验证依赖项）不会自动应用于 MCP 工具，仅通过 Depends\(\) 声明的参数也可能被暴露为客户端可提供的参数。另一位用户称，这项集成将 FastMCP 作为 FastAPI 的依赖项引入，已同时使用两者的用户可能无需更改代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>

</ul>
</details>

**标签**: `#FastAPI`, `#MCP`, `#AI agents`, `#API security`

---

<a id="item-tech-news-5"></a>
### [中国首部人工智能法草案提请初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，尚未正式通过。草案共 6 章 81 条，涵盖人工智能发展、治理和国际合作，并为各行业应用发展预留制度空间。草案提出建立覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系，并明确不履行安全义务、导致安全风险或严重后果等行为的法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 全国人大常委会初次审议是立法审议阶段，草案尚未通过，也未生效。

**标签**: `#AI regulation`, `#China`, `#AI safety`, `#Technology policy`

---

<a id="item-tech-news-6"></a>
### [Cacti 严重漏洞可在特定配置下免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 1.2.0 至 1.2.31 被曝存在严重漏洞：如果 nginx 未先检查文件是否存在就将请求交给 PHP-FPM，攻击者可免登录创建永久管理员账户。该漏洞评分为 9.8，概念验证代码已公开，但尚无修复版本或确认的攻击报告。目前漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款网络监控工具。在相关部署中，nginx 将 PHP 请求交给 PHP-FPM 处理；文件存在性检查可阻止对不存在文件的请求进入这一处理流程。

**「用户应对」** 受影响的 Cacti 管理员可限制访问、为 PHP 位置添加文件存在检查，或设置 cgi.fix\_pathinfo=0，并审查账户及 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#security vulnerability`, `#nginx`, `#PHP-FPM`

---

<a id="item-tech-news-7"></a>
### [Claude Desktop 设备检查测试引发争议](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

据报道，Claude Desktop 内置的 Umber Finch 设备检查模块在一次 Windows 离线测试中执行了 153 次系统查询，并生成包含 136 个字段的报告，涉及设备标识、硬件、网络和安全状态等信息。报道援引 Anthropic 的回应称，这是一项针对部分账号的反滥用测试，用于识别账号农场和转售行为，不读取聊天内容，目前已关闭；若未来将其纳入防滥用机制，公司会进一步说明。现有材料尚未独立证实该模块是恶意软件。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 设备指纹可通过组合硬件标识和系统配置等信息来区分设备，适用于检测账号滥用等场景，但也可能涉及隐私。据报道，Umber Finch 以加密文件随 Claude Desktop 分发，由 Anthropic 服务器提供解密密钥和检查项目。

**「社区讨论」** 一位评论者称，相关模块以加密文件形式分发，可由服务器下发密钥启用，发回的报告也经过加密，因此用户难以检查其内容。评论者认为这种设计削弱了软件的透明度和用户信任；这些技术细节在所提供材料中尚未得到独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes a hidden Claude check that scanned some...</a></li>

</ul>
</details>

**标签**: `#Claude Desktop`, `#software security`, `#AI providers`, `#software supply chain`

---

<a id="item-tech-news-8"></a>
### [会议演讲探讨 Starlink 用户终端安全](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

一场会议演讲介绍了对 Starlink 用户终端的安全研究。评论者称，研究人员向 SpaceX 报告了终端 TFTP 守护进程中的漏洞，SpaceX 在同一天完成修复；现有材料未提供漏洞细节。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端通常被称为“卫星锅”，是用户连接其卫星网络的入口。SpaceX 广泛使用带有硬件保护客户端凭据的双向 TLS（mTLS），以防止未经授权的设备接入。

**「社区讨论」** 一名评论者还称，SpaceX 支付了 10 万美元奖励，并邀请两名学生协助加固其他软件组件；这些细节在所提供的材料中没有得到独立证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40C3</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#hardware security`, `#vulnerability disclosure`, `#satellite internet`

---

<a id="item-tech-news-9"></a>
### [PineDrama 进入美国免费 iPhone 应用榜前五](https://www.theinformation.com/articles/bytedance-bets-microdramas-next-global-hit) ⭐️ 7.0/10

据报道，字节跳动今年 1 月推出的海外短剧应用 PineDrama 在 12 月下旬升至美国苹果免费 iPhone 应用榜第五。该应用的剧集每集长 1 至 3 分钟，免费观看、靠广告变现，并支持使用 TikTok 账号登录。Sensor Tower 数据显示，截至 9 月，PineDrama 累计下载量超过 1 亿次，日活跃用户约 700 万；11 月下载量超过 1400 万次，在海外短剧应用中排在 ReelShort 和 DramaBox 之后。报道称，PineDrama 的免费模式收入仍处于早期阶段。

telegram · zaihuapd · 12月28日 01:49

**「背景」** 微短剧将剧情拆成短集播放；PineDrama 每集约 1—3 分钟，对标国内的红果短剧。海外同类应用还包括 ReelShort 和 DramaBox。

**标签**: `#字节跳动`, `#PineDrama`, `#海外短剧`, `#移动应用`, `#广告变现`

---

<a id="item-tech-news-10"></a>
### [日本放宽无驾驶座自动驾驶车设备要求](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 7.0/10

日本国土交通省宣布，自 12 月 27 日起，不设驾驶座且手动驾驶速度不超过每小时 6 公里的自动驾驶车辆，可免装方向盘、踏板和后视镜等设备。碰撞乘员保护标准的豁免仅适用于无驾驶座货车，乘用车和巴士仍须达标。修订还引入联合国 3 级、4 级自动驾驶国际标准，要求安全性不低于有能力且谨慎的人类驾驶员；新型车自 2027 年 1 月 30 日起适用，继续生产车型自 2028 年 9 月 1 日起适用。

telegram · zaihuapd · 12月28日 02:34

**「背景」** 自动驾驶分级中，3 级系统可在特定条件下执行驾驶任务，但驾驶员须在系统要求时接管；4 级系统则可在限定运行条件下无需驾驶员接管。

**标签**: `#自动驾驶`, `#车辆安全`, `#日本`, `#技术监管`

---

<a id="item-tech-news-11"></a>
### [中国发现针对 Windows AI 开发环境的木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构称，境内发现一种针对 Windows 人工智能开发环境的木马，可在后台驻留、窃取登录凭据并利用 CPU 和 GPU 挖矿。据称，该木马伪装成 Windows 系统服务，使用延时休眠和反调试等手段规避检测，可运行 7 款挖矿程序、挖掘 30 余个币种。其窃取目标包括 Claude Code、Cursor IDE、Telegram、Discord 以及 18 款浏览器中保存的登录凭据；来源未说明传播途径或感染规模。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 木马是一类伪装成正常程序或服务、在设备上执行恶意操作的软件。恶意挖矿则是未经用户同意，调用设备算力进行加密货币挖矿。

**标签**: `#恶意软件`, `#AI 开发安全`, `#凭据窃取`, `#加密货币挖矿`

---

<a id="item-tech-news-12"></a>
### [三家国有大行计划提高 2027 年网络安全预算](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

路透社援引三名知情人士称，工商银行、农业银行和建设银行计划将 2027 年网络安全预算提高约 10% 至 15%，用于系统升级、安全管控和抗量子加密试点，以应对 AI 辅助攻击。其中一家银行计划增幅约 15%，而其 2026 年增幅不足 5%。报道还称，一家国有大行改用抗量子密码每年可能花费超过 5000 万元；自 10 月以来，至少四家银行发布了相关采购信息。

telegram · zaihuapd · 12月28日 12:09

**「背景」** 抗量子密码旨在抵御未来量子计算机可能对现有公钥密码体系造成的威胁。采用这类密码通常需要升级或替换相关加密系统。

**标签**: `#网络安全`, `#抗量子密码`, `#人工智能安全`, `#金融科技`, `#中国银行业`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 的 MAGI-2 分布式推理](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是一个联合生成视频和立体声音频的 482B 参数扩散模型，专家权重和长视频注意力都给 GPU 显存及计算带来压力。作者介绍了 vLLM-Omni 如何跨 GPU 部署该模型，并比较不同优化的成本与效果。

**「方案」** 系统按路由头分片混合专家：八卡各持有两个完整专家组，通过两次全互连交换激活，让专家选择和结果归约留在本地。十秒、720p 样例中，仅将路由专家从 BF16 量化为 NVFP4，使峰值显存从 173.42 降至 89.41 GiB，耗时从 113.36 降至 111.58 秒；但每种配置只测一次，且 NVFP4 的画面误差更大，音频质量未评分。针对长序列，Sol-Attn 近似部分视频块间注意力，同时保留音频、文本和参考块的密集注意力；更快的计算却可能缩短权重预取窗口，导致等待。作者在八张 H100 上的四秒样例观察到部分预取未及时完成，但总时间仍从 62.16 降至 39.81 秒；在八张 B200 上，增加常驻层虽减少传输，单步耗时却仅下降 0.9%，且初始拷贝更慢。

**「启示」** 作者的实验表明，大型多模态模型的推理优化需要同时权衡显存、通信、计算与输出变化：减少某项开销不一定等比例缩短端到端时间。

**标签**: `#mixture-of-experts`, `#distributed inference`, `#diffusion models`, `#quantization`, `#GPU memory offload`

---

<a id="item-tech-blog-2"></a>
### [vLLM Ascend 的硬件插件架构](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 8.0/10

rss · vLLM Blog · 12月28日 00:00

**「背景」** Ascend 团队希望让 vLLM 原生运行于 NPU，而不必维护落后于上游的厂商分叉，也不在核心代码中散布设备分支。仅替换 Worker 或注意力后端虽能实现插件化，却不足以在不复制共享模型代码的情况下优化细粒度算子。

**「方案」** 团队与社区将扩展点深入到算子、复合层、KV 缓存和静态图：例如替换复合注意力层，让完整张量进入融合内核；缓存插件则描述异构页面布局及其物理放置。插件通过 Python 入口点在多进程环境中加载，并用 ModelRegistry 注册独立的前沿模型实现；临时补丁集中管理，待通用接口进入上游后再移除。为跟进上游变化，团队在相关 PR 上静态检查接口差异，并分别针对固定版本和经过验证的上游主线提交运行测试。作者表示，Model Runner V2 仍在探索以数据就绪和同步时机定义契约，避免依赖易变的内部步骤顺序。

**「启示」** 作者认为，硬件插件既要在能支持融合的适当边界开放接口，也要通过上游协作和跨仓库测试控制长期维护成本。

**标签**: `#vLLM`, `#plugin architecture`, `#NPU inference`, `#KV cache`, `#compatibility testing`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI 股震荡与美联储加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

CNBC 回顾称，2026 年市场经历人工智能股震荡和伊朗战争冲击，美联储自 9 月起两次加息，将基准利率上调至 4.00%—4.25%，其中 9 月加息是自 2023 年以来的首次。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 伊朗战争于 2026 年 2 月底爆发，扰乱了全球能源运输；与此同时，美国通胀持续高于美联储 2%的目标。

**「影响」** 战争扰乱石油运输后，美国汽油价格从 2 月下旬的每加仑 2.98 美元升至 3 月下旬的 3.98 美元，增加了驾车者的燃油开支。

**标签**: `#Federal Reserve`, `#oil markets`, `#AI stocks`, `#S&amp;P 500`, `#initial public offerings`

---