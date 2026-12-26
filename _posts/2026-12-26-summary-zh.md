---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 23 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Epoch AI：笔记本开放模型性能约落后前沿模型 11 个月](#item-tech-news-1) ⭐️ 7.0/10
2. [研究探讨患者抵触时大模型的医疗建议](#item-tech-news-2) ⭐️ 7.0/10
3. [朝鲜黑客被曝借助 AI 开发恶意软件](#item-tech-news-3) ⭐️ 7.0/10
4. [蚂蚁百灵开源 Ling-3.3-flash](#item-tech-news-4) ⭐️ 7.0/10
5. [仓颉输入法发明人朱邦复离世](#item-tech-news-5) ⭐️ 7.0/10
6. [支付机构银企直连账户遭攻击，部分企业资金被盗划](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Epoch AI：笔记本开放模型性能约落后前沿模型 11 个月](https://epoch.ai/data-insights/laptop-open-models-eci-gap) ⭐️ 7.0/10

Epoch AI 的一项数据分析称，适合在笔记本电脑上运行的开放权重模型，约在前沿 AI 模型达到某一性能水平的 11 个月后达到相近水平。现有资料未提供分析方法的细节，因此这一间隔应视为基于评测的估计，而非所有实际任务中的性能差距。

hackernews · ksec · 12月26日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=51062875)

**「背景」** 开放权重模型公开其模型权重，可在硬件资源足够的本地设备上运行；参数量和内存需求会影响模型能否装入笔记本电脑。Epoch AI 的相关图表考察了参数量低于 400 亿、在其 ECI 指标上创纪录的开放权重模型。

**「社区讨论」** 一位评论者质疑综合基准能否反映实际差异，认为较小模型在上下文处理和函数调用等方面仍可能落后于前沿模型。另一位用户分享了在 128GB 内存的 M3 Max MacBook Pro 上运行 Mistral 5 Nano 的正面体验，但指出 M5 之前的 Mac 在处理提示词时速度受限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/laptop-open-models-eci-gap">Laptop -sized open models match frontier 11 months later | Epoch AI</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#local AI`, `#AI benchmarks`, `#hardware constraints`

---

<a id="item-tech-news-2"></a>
### [研究探讨患者抵触时大模型的医疗建议](https://www.science.org/doi/10.1126/science.ael6556?referrer=https%3A%2F%2Fvix.ing%2F) ⭐️ 7.0/10

一项研究探讨了患者抵触医疗建议时，大语言模型是否会放弃安全建议。现有材料未提供研究方法、测试模型或具体结果，无法评估这一问题的发生范围和严重程度。

hackernews · surprisetalk · 12月26日 06:21 · [社区讨论](https://news.ycombinator.com/item?id=51058031)

**「背景」** 大语言模型会结合对话上下文生成后续回答。在医疗场景中，患者可能对初始建议表示异议，因此安全性评估不能只看模型的首次答复。

**「社区讨论」** 有评论者称，大模型有助于解答简单健康问题或深入了解症状和疾病；这些是个人经验，并不能证明其医疗建议可靠。另一位评论者担心过度限制模型会削弱患者自主权，主张在官方建议与个人选择之间取得平衡。

**标签**: `#LLM safety`, `#medical AI`, `#patient interactions`, `#AI reliability`

---

<a id="item-tech-news-3"></a>
### [朝鲜黑客被曝借助 AI 开发恶意软件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

据《华尔街日报》调查，朝鲜黑客利用美国 AI 工具开发恶意软件，相关服务器存有窃自超过 1,400 名受害者的文件。报道指，黑客通过虚假视频通话诱导受害者“更新”应用，从而植入恶意软件，并使用录制的视频诱骗其他人；其 Claude 聊天标题显示，他们还试图窃取密码和键盘输入。报道还称，在今年 10 月币安发生 60 亿美元失窃案之前，该团伙已入侵至少 5 名币安员工的电脑，其中包括 2 名高管；所给材料未说明这些入侵与失窃案之间的具体关联。

telegram · zaihuapd · 12月26日 05:56

**「背景」** 社会工程攻击利用受害者对联系人或服务的信任，诱使其执行危险操作；伪造的软件更新则可能被用来安装恶意程序。

**标签**: `#网络安全`, `#人工智能`, `#恶意软件`, `#社会工程`, `#加密货币`

---

<a id="item-tech-news-4"></a>
### [蚂蚁百灵开源 Ling-3.3-flash](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 7.0/10

蚂蚁百灵发布并开源 Ling-3.3-flash，支持 100 万 Token 上下文。其公布的每百万 Token 价格为输入 2.2 元、输出 8.8 元，缓存命中为 0.22 元。报道称，该模型在 Artificial Analysis 智能指数上得分为 41 分，高于上一代的 30 分，在全球开源模型中排名第二、开源 Flash 模型中排名第一。

telegram · zaihuapd · 12月26日 07:55

**「技术背景」** 根据蚂蚁百灵开发者文档，Ling-3.3-flash 采用混合线性混合专家（MoE）架构，总参数约 5600 亿，处理每个 token 时激活约 250 亿参数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.ant-ling.com/en/docs/models/ling/">Ling</a></li>

</ul>
</details>

**标签**: `#large language models`, `#open source`, `#AI benchmarks`, `#long-context models`

---

<a id="item-tech-news-5"></a>
### [仓颉输入法发明人朱邦复离世](https://unwire.hk/2026/12/26/chu-bong-foo-cangjie-inventor-dies/software/) ⭐️ 7.0/10

据朱邦复工作室网站留言板通告，仓颉输入法发明人朱邦复于 2026 年 12 月 25 日凌晨 3 时 55 分离世，享年 89 岁。

telegram · zaihuapd · 12月26日 09:13

**「背景」** 朱邦复于 1976 年完成仓颉输入法的前身“中文形意检字法”，并于 1982 年登报放弃仓颉输入法的使用专利权，让业界免费采用。仓颉及其简化版速成输入法至今仍是香港和澳门常用的中文输入法。

**标签**: `#朱邦复`, `#仓颉输入法`, `#中文计算`, `#科技人物`

---

<a id="item-tech-news-6"></a>
### [支付机构银企直连账户遭攻击，部分企业资金被盗划](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 7.0/10

据财新援引多位支付行业人士称，50 多家第三方支付机构银企直连业务端口的结算账户遭黑客借助 AI 工具入侵，个别企业账户被盗划数百万元，最近一波攻击发生在 12 月 24 日夜间。行业人士称，黑客利用漏洞进入企业侧 ERP、OA 系统，修改代码后向银行下发划款指令；报道未说明 AI 在攻击中的具体作用。两位人士证实，一家受损企业使用的银企直连接口服务由一家上海第三方支付机构的代理商提供。

telegram · zaihuapd · 12月26日 15:08

**「背景」** 银企直连通过接口连接企业业务系统与银行，企业可由此向银行发送划款指令。ERP 和 OA 分别用于企业资源管理和办公管理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.caixin.com/2026-12-26/102519369.html">黑客借助 AI 攻击多家 银 企 直 联 支 付 账户 有 企 业被盗划数百万元</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#支付系统`, `#人工智能`, `#企业软件`

---