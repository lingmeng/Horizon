---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 30 items, 3 important content pieces were selected

---

**Technology News**
1. [Azure Storage Outage Affects Multiple Regions](#item-tech-news-1) ⭐️ 8.0/10
2. [Gravity Linux announces M4 Mac support with Vulkan 1.4](#item-tech-news-2) ⭐️ 7.0/10
3. [Dropbear SSH timing leak reportedly exposes ECDSA private keys](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Azure Storage Outage Affects Multiple Regions](https://m.sohu.com/a/1114383788_313745) ⭐️ 8.0/10

Microsoft said a failure in Azure storage infrastructure across multiple regions has made some storage resources inaccessible and affected other cloud services that depend on them. The outage has lasted more than eight hours. Microsoft said a recent software or configuration change may be involved, but the cause remains under investigation and there is no evidence of a cyberattack. The company has paused routine deployments and begun server recovery; a full restoration time is not yet known.

telegram · zaihuapd · Dec 14, 00:59

**「Background」** Other cloud services depend on Azure’s storage infrastructure, so a storage outage can affect services beyond access to the storage resources themselves.

**「Impact」** Affected Azure customers may be unable to access some storage resources or use cloud services that depend on the affected infrastructure.

**Tags**: `#Microsoft Azure`, `#云存储`, `#服务故障`, `#云基础设施`

---

<a id="item-tech-news-2"></a>
### [Gravity Linux announces M4 Mac support with Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux has announced M4 Mac support with Vulkan 1.4 graphics. The announcement also describes an M5 launch as imminent, but the supplied material does not specify its scope or timing.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**「Background」** Vulkan is a graphics API used by games and other GPU-accelerated applications. Linux needs a compatible GPU driver to expose Vulkan on Apple Silicon hardware.

**「Community discussion」** Commenters highlighted Asahi Linux’s upstream work and hoped that Mac support would reach more Linux distributions. Another commenter argued that Gravity’s beatdropd audio design is superior to Asahi’s speakersafetyd, though that assessment was not independently verified.

**Tags**: `#Linux`, `#Apple Silicon`, `#Vulkan`, `#GPU drivers`

---

<a id="item-tech-news-3"></a>
### [Dropbear SSH timing leak reportedly exposes ECDSA private keys](https://nvd.nist.gov/vuln/detail/cve-2026-146431) ⭐️ 7.0/10

CVE-2026-146431 describes a reported timing leak in Dropbear SSH that allows extraction of an ECDSA private key. The available material does not establish affected versions or the conditions required to exploit it.

hackernews · cyphar · Dec 14, 00:31 · [Discussion](https://news.ycombinator.com/item?id=50883369)

**「Background」** ECDSA is a digital-signature algorithm that SSH can use to authenticate hosts or users. A timing side channel can reveal secret key material through variations in how long signing operations take.

**「Impact」** Administrators of affected Dropbear deployments should update to version 2026.95, which is reported to fix the leak. Devices that cannot be updated may remain vulnerable.

**「Community discussion」** One commenter said ECDSA had been disabled by default in stable OpenWrt releases, though not in recent snapshots; this claim is not independently verified here. Another raised concern that many devices running Dropbear may not receive firmware updates.

<details><summary>References</summary>
<ul>
<li>Dropbear 2026.95 fixes a timing flaw that could expose SSH private keys</li>
<li>CVE-2026-146431: Dropbear SSH · Timing Side Channel | Threat Radar</li>
<li><a href="https://cvecrowd.com/">CVE Crowd | Crowd Intelligence on CVEs</a></li>

</ul>
</details>

**Tags**: `#security`, `#Dropbear`, `#SSH`, `#side-channel attacks`, `#embedded systems`

---