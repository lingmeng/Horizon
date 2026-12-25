---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 28 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [vLLM 0.36.0 扩展模型与硬件支持](#item-tech-news-1) ⭐️ 8.0/10
2. [ZeroTier 披露未授权访问，建议用户重建网络](#item-tech-news-2) ⭐️ 8.0/10
3. [Debian anacron 软件包被指藏有后门](#item-tech-news-3) ⭐️ 8.0/10
4. [日本数字厅系统遭非法访问，约 30 万人信息可能外泄](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM 0.36.0 扩展模型与硬件支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 0.36.0 已发布，新增 Qwen4 MoE、Molmo3 和 Cohere Transcribe 2.0 等模型支持，其中 Qwen4 MoE 支持 NVIDIA、AMD ROCm 和 Intel XPU。注意力与 KV 缓存更新包括通过 FlashAttention 4 在 Hopper SM90 上支持原生 FP8-KV 注意力，以及新的 CAKE 注意力后端。Rust 前端新增 Anthropic \`/v1/messages\` 等接口。发行说明称，Hopper 上针对 GLM-5.3-Flash 的专用解码可使端到端吞吐量提高 11.8% 至 12.0%；这一数字是项目方报告的特定配置结果。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是用于运行和服务大语言模型的开源项目。KV 缓存保存已处理 token 的注意力键和值，供生成后续 token 时复用；使用 FP8 等低精度格式可以降低缓存占用。

**「部署影响」** 默认 PyPI 安装包面向 CUDA 13.2；使用 ROCm 10.1 或 Intel XPU 的用户需要按发行说明指定对应的软件包索引。发行版也提供 CUDA、ROCm、CPU 和 XPU 的 Docker 镜像。

**标签**: `#vLLM`, `#LLM serving`, `#model support`, `#GPU optimization`, `#open source`

---

<a id="item-tech-news-2"></a>
### [ZeroTier 披露未授权访问，建议用户重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 8.0/10

ZeroTier 称，12 月 21 日发现系统遭未授权访问，初步认定访问发生在 2026 年 12 月 18 日至 22 日，涉及内部网络、数据库和有限的账单数据，代码仓库也可能受影响。攻击者可能接触过托管控制器密钥，并可能借此篡改用户网络配置；但公司无法确认密钥是否被访问，也没有证据显示配置遭到篡改。

telegram · zaihuapd · 12月25日 04:13

**「背景」** ZeroTier 的托管控制器用于管理用户网络配置；如果控制器密钥被他人获取，网络配置可能被篡改。

**「用户影响」** ZeroTier 建议用户新建网络并迁移设备、重置多因素认证，并留意账户异常。

**标签**: `#ZeroTier`, `#网络安全`, `#数据泄露`, `#虚拟网络`, `#事件响应`

---

<a id="item-tech-news-3"></a>
### [Debian anacron 软件包被指藏有后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

据转述，谷歌安全团队称在 Debian 的 anacron 2.3-46 至 2.3-53 软件包中发现后门，攻击者可借此以 root 权限运行特定的 4 KB 载荷。团队称该后门自 2025 年 12 月起藏在一项错误修复代码中，并已在本地验证其可用性，于 12 月 23 日通报 Debian。载荷内容及实际影响范围尚不明确，加载更多代码只是推测。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是一种定期任务调度工具，能够在系统重新开机后补运行关机期间错过的任务。它可以 root 身份运行系统任务。

**「影响」** 据报道，已拥有系统有限访问权限的攻击者可能利用后门提升至 root 权限。安装了 anacron 的管理员应检查软件包版本，并关注 Debian 的修复通告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>

</ul>
</details>

**标签**: `#Debian`, `#anacron`, `#供应链安全`, `#后门`, `#Linux 安全`

---

<a id="item-tech-news-4"></a>
### [日本数字厅系统遭非法访问，约 30 万人信息可能外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日称，Mynaportal 电子申请系统和法人设立一站式服务遭外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号和 1.1 万人的账户号码。数字厅于 12 月 19 日检测到异常并停用相关服务；目前尚未确认二次损害，受影响人数可能随调查变动。

telegram · zaihuapd · 12月25日 09:10

**「背景」** Mynaportal 是日本的数字政务门户，相关电子申请系统和法人设立一站式服务分别用于在线办理行政申请和法人设立手续。

**「服务影响」** 相关服务目前暂停，数字厅争取在 2027 年 1 月尽早恢复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digital.go.jp/press/20261225_01">マイナポータルを利用した电子申请システム及び法人设立等ワンストッ...</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#数据泄露`, `#数字政府`, `#日本`

---