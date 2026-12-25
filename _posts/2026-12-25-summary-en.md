---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 28 items, 4 important content pieces were selected

---

**Technology News**
1. [vLLM 0.36.0 expands model and hardware support](#item-tech-news-1) ⭐️ 8.0/10
2. [ZeroTier Reports Unauthorized Access, Recommends Rebuilding Networks](#item-tech-news-2) ⭐️ 8.0/10
3. [Google reports backdoor in Debian anacron packages](#item-tech-news-3) ⭐️ 8.0/10
4. [Japan’s Digital Agency reports possible data exposure affecting 300,000 people](#item-tech-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM 0.36.0 expands model and hardware support](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 0.36.0 adds Qwen4 MoE support across NVIDIA, AMD ROCm, and Intel XPU, alongside models including Molmo3, Cohere Transcribe 2.0, and SigLIP2 NaFlex. It also adds native FP8 KV-cache attention on Hopper SM90 through FlashAttention 4, an NVFP4 KV-cache option, and Anthropic-compatible messages endpoints in the Rust frontend. The release notes report performance gains for several NVIDIA workloads, though the supplied notes are truncated.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is an open-source engine for serving large language models. Its KV cache stores attention keys and values from earlier tokens so they can be reused during text generation.

**「Availability」** Users can install CUDA 13.2 wheels from PyPI, while separate wheel indexes are provided for ROCm 10.1 and Intel XPU. Versioned Docker images are also available for CUDA, ROCm, CPU, and XPU deployments.

**Tags**: `#vLLM`, `#LLM serving`, `#model support`, `#GPU optimization`, `#open source`

---

<a id="item-tech-news-2"></a>
### [ZeroTier Reports Unauthorized Access, Recommends Rebuilding Networks](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 8.0/10

ZeroTier says it discovered unauthorized access on December 21, 2026, and preliminarily believes the access occurred from December 18 to 22. The incident involved its internal network, databases and limited billing data; code repositories may also have been affected. Attackers may have accessed hosted controller keys that could be used to alter customer network configurations, but ZeroTier cannot confirm key access and has found no evidence of tampering. The company recommends creating new networks, migrating devices, resetting multifactor authentication and watching for unusual account activity.

telegram · zaihuapd · Dec 25, 04:13

**「Background」** ZeroTier’s hosted controller keys can be used to alter users’ network configurations.

**Tags**: `#ZeroTier`, `#网络安全`, `#数据泄露`, `#虚拟网络`, `#事件响应`

---

<a id="item-tech-news-3"></a>
### [Google reports backdoor in Debian anacron packages](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google’s security team reports finding a backdoor in Debian anacron package versions 2.3-46 through 2.3-53 that can run a specific 4 KB payload with root privileges. The team says the backdoor was hidden in a bug fix and had been present since December 2025; it verified the backdoor locally and notified Debian on December 23. The payload’s contents and the extent of any real-world impact remain unknown.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron schedules periodic jobs and can run jobs missed while a system was powered off.

**「Impact」** Administrators should check systems for anacron versions 2.3-46 through 2.3-53. The reported backdoor could allow an attacker with limited system access to gain root privileges; the payload’s contents remain unknown.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>

</ul>
</details>

**Tags**: `#Debian`, `#anacron`, `#供应链安全`, `#后门`, `#Linux 安全`

---

<a id="item-tech-news-4"></a>
### [Japan’s Digital Agency reports possible data exposure affecting 300,000 people](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

Japan’s Digital Agency said unauthorized access to its Mynaportal electronic application system and corporate establishment one-stop service may have exposed personal information belonging to about 300,000 people, including names and addresses. The potentially exposed data includes personal identification numbers for about 9,000 people and account numbers for about 11,000. The agency detected an anomaly and suspended the services on December 19; it aims to restore them as early as possible in January. It said no secondary harm has been confirmed, and the figures may change as the investigation continues.

telegram · zaihuapd · Dec 25, 09:10

**「Background」** Mynaportal is a Japanese government portal used for electronic applications. The separate one-stop service supports company establishment procedures.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digital.go.jp/press/20261225_01">マイナポータルを利用した電子申請システム及び法人設立等ワンストッ...</a></li>

</ul>
</details>

**Tags**: `#网络安全`, `#数据泄露`, `#数字政府`, `#日本`

---