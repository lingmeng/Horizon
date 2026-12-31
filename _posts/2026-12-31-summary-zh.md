---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 34 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [Ladybird 浏览器现已支持 Windows](#item-tech-news-1) ⭐️ 7.0/10
2. [视频探讨终端模拟器的指纹识别](#item-tech-news-2) ⭐️ 7.0/10
3. [加州客户将获得联系人工客服的权利](#item-tech-news-3) ⭐️ 7.0/10
4. [网传 glibc 漏洞可通过语言设置提权](#item-tech-news-4) ⭐️ 7.0/10
5. [阿里发布 Qwen-Audio-4 语音模型系列](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen 发布图像生成与编辑模型 Qwen-Image-3.5](#item-tech-news-6) ⭐️ 7.0/10
7. [小米发布 Xiaomi-Robotics-2 具身模型](#item-tech-news-7) ⭐️ 7.0/10
8. [L2 辅助驾驶强制性国标 2027 年起实施](#item-tech-news-8) ⭐️ 7.0/10
9. [希腊拟于元旦起限制 15 岁以下儿童使用社交媒体](#item-tech-news-9) ⭐️ 7.0/10
10. [SpaceX 被指使用 Anthropic 模型训练 Grok](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示官员预计将继续加息](#item-finance-news-1) ⭐️ 8.0/10
2. [甲骨文拟借款购买 OpenAI 芯片](#item-finance-news-2) ⭐️ 7.0/10
3. [市场监管总局规范外卖平台补贴](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 浏览器现已支持 Windows](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立浏览器 Ladybird 现已在 Windows 上提供，Windows 用户可以使用这一浏览器。现有资料未说明版本号、系统要求或兼容性限制。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一款从零开发、独立于 Chromium 的浏览器。浏览器引擎负责解析网页内容并将其渲染出来。

**「社区讨论」** 一位开发者表示已在终端图形框架中使用 Ladybird 作为网页渲染后端，并看好其嵌入式用途。另一位用户称，在 macOS 上测试时，部分高负载 Canvas 页面比 Chrome 稍慢，一个 WebAssembly 音乐应用的延迟也更高；这些只是个人测试体验。

**标签**: `#Ladybird`, `#Web browsers`, `#Browser engines`, `#Windows`

---

<a id="item-tech-news-2"></a>
### [视频探讨终端模拟器的指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

这段视频探讨终端模拟器在收到精心构造的转义序列后，可能泄露哪些可用于识别的信息。现有材料未提供演示的完整技术细节或适用范围。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端转义序列可用于控制显示或查询终端状态，部分查询会触发自动回复。此类序列过去也曾带来安全问题，例如通过窗口标题查询的回复注入命令。

**「社区讨论」** 评论者 jquast 称，即使终端不主动表明身份，也可能通过其 Unicode 字符宽度测量结果或光标位置报告的响应延迟来识别。另一位评论者质疑自动检测的可靠性和隐私影响，建议直接询问用户希望看到什么输出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/playlist">Playlist for &quot;40C3: Model Citizens&quot; - media.ccc.de</a></li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#escape sequences`

---

<a id="item-tech-news-3"></a>
### [加州客户将获得联系人工客服的权利](https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/) ⭐️ 7.0/10

据报道，加州客户将很快获得与人工客服交谈的权利。现有材料未说明该规定的完整适用范围或具体生效时间。

hackernews · cainxinth · 12月30日 14:15 · [社区讨论](https://news.ycombinator.com/item?id=51119124)

**「背景」** 加州 AB 1609《人工客服权利法》要求适用的大型企业披露客服聊天机器人的使用，并提供转接人工客服的途径。

**「社区讨论」** 一位用户称，自己注册网络银行时遇到手机号关联旧账户的问题，却只能通过邮件与 AI 客服沟通。另一些评论者认为，客服能否解决问题比服务由人还是 AI 提供更重要；也有人质疑照本宣科、缺乏处理权限的人工客服能否带来改善。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethiquettes.ai/ai-laws/california-ab-1609-human-customer-service/">California AB 1609: Right to Human Customer Service Act</a></li>

</ul>
</details>

**标签**: `#AI customer support`, `#technology regulation`, `#California`, `#customer service`

---

<a id="item-tech-news-4"></a>
### [网传 glibc 漏洞可通过语言设置提权](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 7.0/10

sysxplore 称，glibc 存在一个潜伏约 26 年的漏洞，本地普通用户可利用语言设置获得 root 权限。帖子声称，Wakefield 的 AI 智能体在测试德语报错信息时发现问题，并在 Ubuntu、Debian 和 Fedora 上取得了 root 权限。帖子还称漏洞已于 12 月 8 日修复，但未提供 CVE 编号、受影响版本或足够的验证细节。

telegram · zaihuapd · 12月30日 05:37

**「背景」** glibc 是许多 Linux 程序依赖的 C 标准库，负责语言环境和字符编码处理等基础功能。部分 setuid 程序运行时拥有文件所有者的权限；如果所有者是 root，处理用户可控设置时的漏洞可能导致本地提权。

**「用户影响」** Linux 系统管理员可查看所用发行版的安全公告，并确认 glibc 更新状态；现有信息不足以判断哪些版本受影响或已获得修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>

</ul>
</details>

**标签**: `#Linux`, `#glibc`, `#privilege escalation`, `#security vulnerabilities`

---

<a id="item-tech-news-5"></a>
### [阿里发布 Qwen-Audio-4 语音模型系列](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

阿里巴巴发布 Qwen-Audio-4 语音模型系列，涵盖实时交互（Live）、语音合成（TTS）和语音识别（ASR），三款模型已通过千问 AI 平台提供 API。TTS 支持 138 种语言和 24 种方言，中文错误率为 2.16%；Live 价格低至每分钟 0.18 元。据报道，TTS 在 Artificial Analysis 榜单的语音合成和声音复刻两项中排名第一，但来源未提供评测方法。部分后训练在阿里自研的平头哥真武 810 芯片上完成。

telegram · zaihuapd · 12月30日 07:04

**「榜单背景」** Artificial Analysis 的语音合成榜单根据用户对同一文本生成的语音样本进行盲测投票，并以 Elo 评分排序。其声音复刻榜单则比较用户对声音保真度、响应质量及整体表现的偏好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice">Text to Speech Leaderboard - Top AI Speech Models ...</a></li>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice">Controlled Voice Leaderboard - Top AI Voice Cloning Models ...</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#speech models`, `#text-to-speech`, `#speech recognition`, `#AI APIs`

---

<a id="item-tech-news-6"></a>
### [Qwen 发布图像生成与编辑模型 Qwen-Image-3.5](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 发布 Qwen-Image-3.5，支持文生图、图生图和多轮编辑，最多可参考 10 张图片，并能原生输出 RGBA 透明图像、渲染数十种语言。官方称，模型经过 100 轮以上编辑仍能保持像素级一致，但目前缺少独立评测。价格按图片计费：输入每张 0.008 美元，1K 和 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 多轮编辑是在已有图像的基础上连续提出修改指令。RGBA 格式在红、绿、蓝色通道之外增加透明度通道，便于将图像与其他背景合成。

**标签**: `#Qwen`, `#图像生成`, `#图像编辑`, `#多模态模型`, `#API 定价`

---

<a id="item-tech-news-7"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，并计划开源模型、提供 API 服务。小米称，该模型驱动两台机器人在汽车工厂拆料箱工位连续自主作业 20 小时，折叠了 3,294 个料箱；在 48 项开放任务评测中，平均任务进度为 78.1%，成功率为 54.2%。小米还称，该模型使用五分之一的微调数据即可达到上一代使用全量数据的表现；这些结果尚未获得独立验证。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身模型旨在让机器人结合对环境的感知生成动作，以完成物理世界中的任务。微调则是利用特定任务的数据调整已有模型，使其适应具体作业场景。

**标签**: `#具身智能`, `#机器人`, `#工业自动化`, `#模型开源`

---

<a id="item-tech-news-8"></a>
### [L2 辅助驾驶强制性国标 2027 年起实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）将于 2027 年 1 月 1 日起实施。这是中国首个针对 L2 级组合驾驶辅助的强制性国家标准，按功能分为基础单车道、基础多车道和领航驾驶辅助三类。标准涉及驾驶员状态检测、人机交互和数据记录，并将施工区域识别与响应、环岛通行等纳入试验场景；报道未提供具体技术指标。

telegram · zaihuapd · 12月30日 13:38

**「背景」** L2 组合驾驶辅助可同时辅助车辆控制转向和加减速，但驾驶员仍须持续监督驾驶环境并随时接管，不能将其视为无需驾驶员负责的自动驾驶。

**标签**: `#辅助驾驶`, `#汽车安全`, `#国家标准`, `#智能网联汽车`

---

<a id="item-tech-news-9"></a>
### [希腊拟于元旦起限制 15 岁以下儿童使用社交媒体](https://thenextweb.com/news/greece-social-media-ban-under-15-starts-1-january) ⭐️ 7.0/10

据报道，希腊将从 2027 年 1 月 1 日起禁止 15 岁以下儿童使用社交媒体，并成为欧盟首个实施此类全国性禁令的国家。禁令覆盖 Facebook、Instagram、TikTok 和 LinkedIn；YouTube 和 Snapchat 只限制社交功能。报道说，该法按出生年份划线：2012 年出生者仍可使用，2013 年出生者须等到 2028 年 1 月 1 日。Meta 和 TikTok 已承诺停用未成年账号，违规平台最高可能被处以相当于全球年销售额 6%的罚款；具体法律细节尚未独立核实。

telegram · zaihuapd · 12月30日 15:23

**「背景」** 落实未成年人使用限制需要核验用户年龄。希腊总理此前表示，平台须设计兼顾用户隐私的年龄核验方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.avenews.am/en/posts/greece-under-15-social-media-ban">Greece ’s parliament bans social media for children under 15</a></li>

</ul>
</details>

**标签**: `#社交媒体`, `#未成年人保护`, `#科技监管`, `#希腊`, `#平台合规`

---

<a id="item-tech-news-10"></a>
### [SpaceX 被指使用 Anthropic 模型训练 Grok](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》援引知情人士报道，SpaceX 工程师曾使用 Anthropic 的 AI 模型训练 Grok 聊天机器人。Anthropic 高管提出异议后，SpaceX 叫停了涉及数百名员工的 Grok 训练项目，并关闭员工对 Anthropic 模型的访问；特斯拉工程师的访问也在同期被切断。几天后，特斯拉工程师和部分 SpaceX 工程师恢复访问，但参与 Grok 训练的 SpaceX 工程师被永久切断访问。

telegram · zaihuapd · 12月30日 15:59

**「背景」** 训练 AI 模型需要数据，其他模型生成的输出也可以用于训练。但现有报道没有说明 SpaceX 工程师使用 Anthropic 模型训练 Grok 的具体方式。

**标签**: `#Anthropic`, `#Grok`, `#SpaceX`, `#AI 模型训练`, `#科技行业`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示官员预计将继续加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

美联储会议纪要显示，几乎所有与会官员预计还需加息；部分官员认为，若通胀未能明显向 2%的目标回落，可能需要单次加息 0.5 个百分点。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 美联储在 12 月 8 日至 9 日的会议上一致同意加息 0.25 个百分点，将联邦基金利率目标区间上调至 4%—4.25%；美国通胀已连续近六年高于 2%的目标。

**标签**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#monetary policy`

---

<a id="item-finance-news-2"></a>
### [甲骨文拟借款购买 OpenAI 芯片](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引知情人士报道，甲骨文已安排向博通借款至多 157 亿美元，购买 OpenAI 的定制芯片，并可将芯片租给 OpenAI。两家公司披露的监管文件条款一致，但未点名交易对手或芯片。

telegram · zaihuapd · 12月30日 07:31

**「背景」** 甲骨文和博通在监管文件中披露的条款一致，但均未点名交易对手或芯片。

**标签**: `#甲骨文`, `#博通`, `#OpenAI`, `#芯片融资`

---

<a id="item-finance-news-3"></a>
### [市场监管总局规范外卖平台补贴](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局发布外卖补贴规范，禁止平台强制商家参与补贴或要求商家、骑手承担补贴成本。平台开展补贴须至少提前 7 日公开补贴金额、类型及起止时间等规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局此前于 2026 年 6 月就这十条规范的征求意见稿公开征求意见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://paper.people.com.cn/rmrb/pc/content/202606/18/content_30163765.html">我国将 规 范 外 卖 平 台 补 贴 行 为</a></li>

</ul>
</details>

**标签**: `#平台监管`, `#外卖行业`, `#补贴政策`, `#反不正当竞争`

---