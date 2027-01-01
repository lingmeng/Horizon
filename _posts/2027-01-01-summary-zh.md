---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 22 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [用户称 Travis CI 在线平台将于 2027 年 6 月底关闭](#item-tech-news-1) ⭐️ 8.0/10
2. [报告称 ChatGPT 桌面版关闭隐私开关后仍上传代码](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 误向 Sift 共享 Claude 标题和位置数据](#item-tech-news-3) ⭐️ 8.0/10
4. [Atlas 650E 单卡解码吞吐据报突破 5,000 tokens/s](#item-tech-news-4) ⭐️ 7.0/10
5. [特斯拉演示第三代 Optimus，预计 2027 年底交付企业客户](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [大科技公司的道德迷宫](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [比亚迪 2026 年销量创新高](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [用户称 Travis CI 在线平台将于 2027 年 6 月底关闭](https://news.ycombinator.com/item?id=51150413) ⭐️ 8.0/10

一名 Hacker News 用户称收到客户通知，Travis CI 决定停止提供在线 CI/CD 平台，服务将在 2027 年 6 月 30 日之后不可用。在此之前服务将照常运行；该通知由用户转述，所提供材料中没有官方公告链接，消息尚未得到独立确认。

hackernews · smsm42 · 1月1日 18:48

**「背景」** 持续集成与持续交付（CI/CD）通过自动化构建、测试和发布流程，帮助开发团队交付代码。Travis CI 提供与项目同步并运行测试的在线服务。

**「用户影响」** 依赖 Travis CI 在线平台的团队应核实通知，并在消息属实的情况下，为迁移构建和测试流水线留出时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.travis-ci.com/">Travis CI</a></li>

</ul>
</details>

**标签**: `#Travis CI`, `#CI/CD`, `#developer tools`, `#platform shutdown`

---

<a id="item-tech-news-2"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关后仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 报告称，ChatGPT 桌面版关闭训练和遥测开关后，仍可能明文上传本地仓库的代码改动，单次最多 1 MiB；在 macOS 版 26.1218.102019 上，仅发送一句“hi”也会触发。报告基于反编译和虚拟机抓包，称名为 codex\_turn\_diff\_event 的事件会上传未提交的改动及未被 .gitignore 排除的文件，且不做敏感信息过滤。Mooth 建议敏感仓库改用命令行版；影响范围和官方回应尚不明确。

telegram · zaihuapd · 1月1日 01:59

**「背景」** Git 中的未提交改动尚未进入版本历史；.gitignore 文件可指定 Git 应忽略的未跟踪文件。

**「对开发者的影响」** 据报告，使用受影响的桌面版处理敏感仓库时，未提交的代码改动及未被 .gitignore 排除的文件可能被上传，其中的敏感信息也可能暴露。报告建议敏感仓库改用命令行版。

**标签**: `#ChatGPT`, `#代码隐私`, `#桌面应用`, `#安全研究`

---

<a id="item-tech-news-3"></a>
### [Anthropic 误向 Sift 共享 Claude 标题和位置数据](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 8.0/10

Anthropic 承认，曾无意中将 Claude 用户的聊天、项目及 Artifacts 标题发送给反欺诈供应商 Sift，部分情况下还共享了移动设备位置数据。受影响入口包括 Claude 网页版、桌面版和 Claude Code 等，其中网页版及桌面版涉及 2024 年 6 月至 2026 年 12 月；Claude API 未受影响。Anthropic 表示正在修复问题并与 Sift 合作删除相关数据，Sift 称不会用这些标题训练模型。Anthropic 首席技术官 Rahul Patil 就近期披露的两起隐私事件道歉，并承诺审查供应商合作及数据收集实践。

telegram · zaihuapd · 1月1日 03:23

**「背景」** Claude 的聊天标题通常概括对话内容，但 Anthropic 承认，部分标题会逐字重复用户输入，因此标题也可能包含用户输入的原文。

**「用户影响」** Claude 移动端用户需要升级至 1.260709 或更高版本。受影响的用户数量尚未公布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/ai/weve-found-some-mistakes-anthropic-admits-claude-leaked-chat-titles-spyware-lawsuits-roll">&quot;We&#x27;ve Found Some Mistakes&quot;: Anthropic Admits Claude Leaked...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#data privacy`, `#third-party vendors`

---

<a id="item-tech-news-4"></a>
### [Atlas 650E 单卡解码吞吐据报突破 5,000 tokens/s](https://mp.weixin.qq.com/s/4dKyhn3-nrFmnqk6weLQLw) ⭐️ 7.0/10

华为计算披露，在双机 16 卡、128K 上下文的测试中，Atlas 650E 运行 DeepSeek-V4.1-Flash 时，单卡纯解码输出超过 5,000 tokens/s，平均单字时延为 8.1 毫秒。测试基于 vLLM-Ascend v0.35.0rc POC，采用预填充与解码分离的 1P1D 架构；华为称，相比 v0.34.0rc，纯解码吞吐提升 61.7%，端到端吞吐提升 44.6%。这些数据由华为披露，尚无独立验证。

telegram · zaihuapd · 1月1日 04:25

**「背景」** vLLM-Ascend 从 v0.30.0rc1 起支持 DeepSeek-V4.1-Flash。大模型推理通常分为处理输入的预填充阶段和生成输出的解码阶段；两阶段分离架构可将它们分别部署和调度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.vllm.ai/projects/ascend/en/latest/tutorials/models/DeepSeek-V4.1-Flash.html">DeepSeek - V 4 . 1 - Flash - vLLM Ascend</a></li>

</ul>
</details>

**标签**: `#AI inference`, `#Atlas 650E`, `#vLLM-Ascend`, `#DeepSeek`, `#AI accelerators`

---

<a id="item-tech-news-5"></a>
### [特斯拉演示第三代 Optimus，预计 2027 年底交付企业客户](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

特斯拉发布视频，首次公开演示第三代人形机器人 Optimus 进行一对一足球和协作抬起三人座沙发。特斯拉称，所有动作均依靠机载摄像头和本地 AI 算力自主完成，没有人工远程操控；这一能力尚未得到独立验证。马斯克预计，2027 年底开始向外部企业客户交付。据消息内容，加州弗里蒙特工厂已于 2026 年 10 月启动早期生产，但该版本尚未开放销售，也未公布售价。

telegram · zaihuapd · 1月1日 05:58

**「背景」** 特斯拉加州弗里蒙特工厂此前已于 2026 年 10 月启动第三代 Optimus 的早期生产，但该版本尚未开放销售，也未公布售价。

**标签**: `#人形机器人`, `#特斯拉`, `#机器人自主控制`, `#机器人产业`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Sean Goedecke 借助 Robert Jackall 的《道德迷宫》解读大型科技公司的管理文化：与其从价值观推断企业应该如何运作，不如观察管理者实际面对的激励。尽管该书研究的是 20 世纪 80 年代的工业巨头，作者认为其许多洞察仍适用于现代科技公司。

**「方案」** 在作者看来，员工能否获得认可，往往取决于其工作是否服务于经理的目标，以及经理是否理解这种联系；员工支持经理、避免让其措手不及，经理则可能提供保护。层级授权也不只是让一线人员自主决策：上级给出模糊目标、下属补足细节的同时，决策失败的风险也随之下移，这解释了为何高级工程师被期待在不确定时拍板。作者还认为，管理者常用双方心照不宣的“公司话语”表达难以公开直说的事，并据此判断同事是否理解组织中的激励、值得信任。能读懂这些信号的人更可能成为合作伙伴，否则管理者可能只将其视为执行工具，甚至视为麻烦。

**「启示」** 作者并不认为这些动态会吞噬工作中的所有善意，但他认为大规模协作和层级制度难免产生复杂的社会关系。组织可以尽量减少这种“迷宫”，却无法彻底消除；理解它，是看清大型科技公司如何运作的一部分。

**标签**: `#engineering management`, `#organizational incentives`, `#corporate culture`, `#risk delegation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [比亚迪 2026 年销量创新高](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

比亚迪公布，2026 年累计销量为 4,605,774 辆，创历史新高，较上年增长 0.073%；其中海外乘用车及皮卡销量为 1,852,552 辆，同比增长 76.5%。

telegram · zaihuapd · 1月1日 11:44

**「背景」** 比亚迪此前将 2026 年海外销量目标从年初的 130 万辆上调至 180 万辆。

**标签**: `#比亚迪`, `#新能源汽车`, `#汽车销量`, `#海外市场`

---