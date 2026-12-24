---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> 从 31 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [anacron 上游版本被指存在后门](#item-tech-news-1) ⭐️ 8.0/10
2. [Arm 黑苹果使用 AMD RDNA3 Metal 驱动](#item-tech-news-2) ⭐️ 7.0/10
3. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10
4. [黄仁勋称英伟达将成为前沿 AI 模型公司](#item-tech-news-4) ⭐️ 7.0/10
5. [ChatGPT 和 Codex 推出文字生成声音功能](#item-tech-news-5) ⭐️ 7.0/10
6. [腾讯开源 Hy4.1 Flash，增强电脑操作能力](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [美方称中美贸易协议延长六个月](#item-finance-news-1) ⭐️ 7.0/10
2. [追觅搁置赴港上市计划并寻求京东纾困](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [anacron 上游版本被指存在后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

据报道，anacron 上游代码自 2025 年 12 月起存在后门，受影响版本为 2.3-46 至 2.3-53。评论者称，Ubuntu 26.10 和 Kali Linux 曾发布受影响的软件包，但 Debian 稳定版使用的版本较旧，不在受影响范围内；现有材料未说明后门的具体机制。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是一款周期性任务调度工具，适用于不持续运行的机器：它可以在下次运行时补执行关机期间错过的任务。

**「影响」** 使用 anacron 的用户应检查已安装的软件包版本，尤其是在使用 Ubuntu 26.10、Kali Linux 或 Debian testing、sid 时。

**「社区讨论」** 一位评论者在虚拟机中测试后指出，仅查找 /tmp 中大小为 4096 字节的文件可能漏报：文件在执行后可能因邮件头而变大，也可能已被删除。

**标签**: `#supply-chain-security`, `#anacron`, `#linux`, `#backdoor`

---

<a id="item-tech-news-2"></a>
### [Arm 黑苹果使用 AMD RDNA3 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

文章介绍了一台基于 Arm 的黑苹果电脑，以及适用于 AMD RDNA3 GPU 的 Metal 驱动。现有材料未说明驱动的实现方式、功能完整性或兼容性测试结果。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 指在非苹果电脑上运行 macOS。Metal 是苹果平台的图形与计算接口，需要驱动程序与底层 GPU 配合工作。

**「社区讨论」** 评论者 steelbrain 表示，Metal 驱动开发缺少面向作者的规格文档，并建议使用其 metal2vulkan 项目的一致性测试套件测试该驱动。另一位评论者分享了此前排查问题时难以识别黑苹果硬件的经历。

**标签**: `#Hackintosh`, `#Arm`, `#Metal`, `#AMD RDNA3`, `#GPU drivers`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰一家法院下令 Meta 停止在荷兰销售其智能眼镜。所提供的材料未说明裁决适用的具体产品范围或生效条件。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 的智能眼镜外观与普通眼镜相似，可用于拍摄。旁观者可能不知道自己正被录制，也未必同意被拍摄。

**「社区讨论」** 有评论者担忧，旁人难以区分普通眼镜与智能眼镜，也难以判断自己是否正在被拍摄。另一位评论者则质疑，为何商店监控和其他隐蔽摄像设备似乎没有受到同样对待。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over ...</a></li>

</ul>
</details>

**标签**: `#Meta`, `#smart glasses`, `#privacy`, `#technology regulation`

---

<a id="item-tech-news-4"></a>
### [黄仁勋称英伟达将成为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据报道，英伟达首席执行官黄仁勋表示，公司将成为一家前沿 AI 模型公司。提供的材料没有说明具体模型、时间表或产品发布安排。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 英伟达是 AI 芯片供应商，也已涉足物理 AI、机器人和生物学领域。黄仁勋称，公司在这些领域已处于前沿。

**「社区讨论」** 有评论者认为，英伟达开发前沿模型可能增加竞争，但也会使其与现有客户竞争。另一位评论者关注机器人应用，认为工厂在本地运行推理有助于降低延迟，并避免网络中断影响机器人运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#frontier AI models`, `#AI industry`, `#robotics`

---

<a id="item-tech-news-5"></a>
### [ChatGPT 和 Codex 推出文字生成声音功能](https://deploymentsafety.openai.com/sound) ⭐️ 7.0/10

OpenAI 为 ChatGPT 和 Codex 的 Go 及以上付费方案用户推出声音生成功能，可根据文字描述生成音效、环境声、器乐和语音，但不支持编辑已有录音。该功能由新训练的模型驱动，在生成前后进行内容审查，并为音频嵌入谷歌 DeepMind 的 SynthID 水印。OpenAI 称，自残和性内容类别的综合拦截率分别为 96.3% 和 96.6%，是各类别中最低的；来源未说明测试依据。

telegram · zaihuapd · 12月24日 04:16

**「背景」** 音频水印通过在声音数据中嵌入可检测的标记，辅助识别内容来源；它与检查内容是否违规的安全审查不同。

**标签**: `#OpenAI`, `#声音生成`, `#ChatGPT`, `#AI 安全`

---

<a id="item-tech-news-6"></a>
### [腾讯开源 Hy4.1 Flash，增强电脑操作能力](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167&amp;amp;signature=MaeB1Lm*NsHIONrjx0odosrgFnXSCctkWTL68FPNWgX2w*ZB6aSSiBAEoshe8fzK-BGJpYN90u2r3bWixE25RqcUQiHplk2peY3hsnK6*pIZ7USzto7ei6sFSIaDIsH4&amp;amp;new=1&amp;amp;poc_token=HN3ELGujhgsgIcDa4snq06FfJnSwH8w_cgv5Ho_c) ⭐️ 7.0/10

腾讯 Hy 团队发布并开源 Hy4.1 Flash，重点增强办公、前端开发和电脑操作能力。该模型总参数为 2200 亿，每个 token 激活 120 亿参数，支持图文输入和 100 万 token 上下文。腾讯称其在 OSWorld 2.1 上的任务成功率为 74.9%，比 Hy4 Flash 提高 6.8 个百分点；该成绩未经独立核实。Hy4.1 Flash 定价与前代持平，旗舰模型 Hy4 也同步更新，旨在减少过度思考和 token 消耗，价格不变。

telegram · zaihuapd · 12月24日 07:34

**「背景」** 模型的总参数量与每个 token 激活的参数量不同：后者指处理一个 token 时实际参与计算的参数，可能只是总量的一部分。OSWorld 2.1 是用于评估模型完成电脑操作任务能力的基准。

**标签**: `#large language models`, `#open source`, `#computer use`, `#multimodal AI`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美方称中美贸易协议延长六个月](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 7.0/10

美国财长贝森特称，中美同意将釜山贸易协议延长六个月至 2027 年 7 月 10 日；中方尚未证实。该协议涉及维持较低关税及放宽稀土等出口限制。

telegram · zaihuapd · 12月24日 01:32

**「背景」** 中美于 2025 年 10 月达成该协议，同意维持较低关税并放宽稀土等出口限制，2026 年 9 月曾将协议延长至 2027 年 1 月。

**标签**: `#中美贸易`, `#关税`, `#出口管制`, `#供应链`

---

<a id="item-finance-news-2"></a>
### [追觅搁置赴港上市计划并寻求京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

据 Telegram 转述的路透社报道，知情人士称，追觅在扩张融资受阻后，已搁置 2027 年赴港上市计划，收缩业务并寻求京东纾困。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅是一家生产扫地机器人等清洁家电的企业；据路透社援引知情人士称，其扩张依赖地方国资，今年 6 月地方基金审批收紧后融资受阻。

**「影响」** 报道援引内部软件数据显示，业务收缩期间，追觅员工人数在四个月内减少约 1 万人，至 1.3 万人。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chejiahao.autohome.com.cn/info/27167113">chejiahao.autohome.com.cn/info/27167113</a></li>

</ul>
</details>

**标签**: `#追觅科技`, `#地方国资`, `#企业融资`, `#裁员`, `#京东`

---