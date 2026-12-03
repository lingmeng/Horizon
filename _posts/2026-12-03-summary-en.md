---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 38 items, 19 important content pieces were selected

---

**Technology News**
1. [Prelude — Open 9B European LLM Release](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax M4: natively multimodal MoE report](#item-tech-news-2) ⭐️ 8.0/10
3. [Tailscale v1.106: post-quantum ephemeral key exchange](#item-tech-news-3) ⭐️ 8.0/10
4. [Acrobat Pro 2020 perpetual activations failing; vendor response unclear](#item-tech-news-4) ⭐️ 8.0/10
5. [Cloudflare commits to full post‑quantum transition by 2027](#item-tech-news-5) ⭐️ 8.0/10
6. [Big Tech Joint Statement on Post‑Quantum Cryptography](#item-tech-news-6) ⭐️ 8.0/10
7. [Anthropic Claude on-prem via AWS AI Factories](#item-tech-news-7) ⭐️ 8.0/10
8. [South Korea &\#x27;National AI&\#x27; performance claim vs independent benchmark](#item-tech-news-8) ⭐️ 8.0/10
9. [Alien Chat developers convicted for producing and distributing obscene materials](#item-tech-news-9) ⭐️ 8.0/10
10. [China proposes mandatory standard banning emotional-dependence in humanoid robots](#item-tech-news-10) ⭐️ 8.0/10
11. [How Far Behind Are Open-Weight Models?](#item-tech-news-11) ⭐️ 7.0/10
12. [misa77: Up to 3x faster decompression than zstd](#item-tech-news-12) ⭐️ 7.0/10
13. [Cloudflare Turnstile now available in mainland China](#item-tech-news-13) ⭐️ 7.0/10
14. [DeepSeek sets L1–L3 standards for open-sourcing model weights](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [Crypto firms lend $450M to Trump Media](#item-finance-news-1) ⭐️ 8.0/10
2. [Foundation fires co-founder after $4.6M loan dispute](#item-finance-news-2) ⭐️ 7.0/10
3. [CFTC proposes limits on prediction‑market incentives and marketing](#item-finance-news-3) ⭐️ 7.0/10
4. [Bitcoin selloff blamed on capital competition with AI](#item-finance-news-4) ⭐️ 7.0/10
5. [Secondhand platforms report sellers&\#x27; income to tax authorities](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Prelude — Open 9B European LLM Release](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude, a 9-billion-parameter language model produced by the OpenEuroLLM effort, has been published as an open European release with its base, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training code/configuration, Weights &amp; Biases training logs, and evaluation results all released under the permissive Apache 2.0 license. The artifact release gives researchers and engineers direct access to model weights and the full training pipeline for reproducibility and inspection; an instruction-tuned \(instruct\) variant is still pending, and the project has signalled a larger 32B model is in progress rather than already available.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Why a fully open model release matters」** Open-source LLM releases gain value when they publish model weights, training data, training code and run logs so other researchers can reproduce training, evaluate behavior, and adapt models; Prelude is presented as such a release.  The project describes Prelude as a 9B dense base model that runs with common stacks \(transformers, vLLM, SGLang\) and hosts checkpoints and a training progress tracker on Hugging Face, with the training runs performed on the Leonardo \(CINECA\) system.

**「Impact」** Because the checkpoints, data, training code, and logs are published under Apache 2.0, teams can reproduce training runs, audit the data and training procedure, and build derived or commercial products without copyleft restrictions; however, anyone needing an assistant-style, instruction-tuned model should expect to perform their own tuning or wait for the pending instruct release. Users planning to adopt Prelude should verify runtime and tooling compatibility with their inference stack before deployment and treat intermediate checkpoints as useful artifacts for analysis or custom fine-tuning.

**「Community discussion」** Commenters praised the project for being genuinely open — including code, data, and public training logs — and noted the value of full observability \(examples from users like maxloh and armcat\). Others highlighted that a 32B model is being tracked publicly \(prideout\) while some expressed skepticism about whether initiatives like this will deliver large practical impact or are driven by funding motives \(smayokart\).

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#large-language-model`, `#model-release`, `#transparency`, `#europe`

---

<a id="item-tech-news-2"></a>
### [MiniMax M4: natively multimodal MoE report](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published a technical report and GitHub entry for M4, a natively multimodal Mixture‑of‑Experts \(MoE\) model described as having 2.74 trillion total parameters, about 66 billion activations per token, and a 1,000,000‑token context window; the model weights have not been released. The authors claim M4 leads open models on long‑horizon programming and agent tasks and report single‑chip decode throughput of 1,589 tps \(100 tps per user\) on Huawei Ascend 950DT, plus higher serving efficiency than a smaller open model running on an NVIDIA GB300; those performance and hardware‑efficiency numbers are author/community claims and are not independently verified in the report.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Concepts: Mixture-of-Experts and natively multimodal models」** Mixture-of-Experts \(MoE\) architectures increase a model&\#x27;s effective parameter capacity by maintaining many specialized &\#x27;expert&\#x27; sub-networks and routing each input token to a small subset of those experts, which can raise total parameters while keeping per-token compute and memory lower than an equivalently large dense model. A natively multimodal model is trained end-to-end to accept and fuse multiple input modalities \(for example, text and images\) rather than combining separate unimodal components; in open-source practice, the term “open-weight” normally indicates that trained model weights are published for public use and inspection.

**「Immediate consequence」** Practitioners should treat the deployment and efficiency claims as provisional: without published weights and independent benchmarks, teams should wait before adopting M4 for production and plan for MoE‑specific runtime and memory/communication support \(routing, expert sharding and large‑context token handling\) if they intend to evaluate or deploy the architecture.

**「Community reactions」** Commenters praised the technical report&\#x27;s breadth and detail \(noted by jaen\) and expressed excitement about the claimed cost‑efficiency on Huawei chips \(jiraiyasarutobi\), while others warned that previous MiniMax releases \(M2/M3\) showed overfitting in real‑world use and urged caution until independent evaluations arrive \(ianlevesque\).

**Tags**: `#multimodal`, `#mixture-of-experts`, `#open-source-model`, `#hardware-efficiency`, `#research-report`

---

<a id="item-tech-news-3"></a>
### [Tailscale v1.106: post-quantum ephemeral key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 ships a post-quantum ephemeral key-exchange option for its VPN connections, giving ephemeral session-key agreement that is intended to be quantum-resistant. The change improves the key-exchange step used when establishing tunnels but does not itself replace or provide full post-quantum authentication for the protocol \(so authentication and MITM protection still rely on the existing, classical primitives\). This is a production rollout in Tailscale v1.106 rather than a proposal or lab prototype.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Why hybrid post‑quantum key exchange matters」** Post‑quantum \(PQ\) key exchange uses KEMs that aim to resist future quantum‑computer attacks; practical deployments have started as hybrid constructions that combine an existing classical exchange \(so current authentication still works\) with a PQ KEM. Hybrid PQ key exchange is already being negotiated by browsers and some SDKs \(for example, X25519+MLKEM768\), and other VPN/mesh projects have added PQ layers in front of WireGuard, so Tailscale&\#x27;s change follows an emerging pattern of deploying PQ KEX first. 

**「Immediate consequence for users」** Operators and clients that upgrade to v1.106 gain quantum-resistant protection for ephemeral session keys, reducing the risk that recorded traffic could be decrypted later by a large quantum computer; however, because authentication remains classical, administrators should not treat the upgrade as complete post-quantum migration and should plan follow-up work on authentication, key management, and interoperability testing before relying on full quantum-safe guarantees.

**「Community reactions」** Some commentators praised the fast, practical rollout and ease of use, while others \(notably tptacek\) emphasized that this provides only quantum-resistant ephemeral key exchange and does not eliminate possible MITM risks because it does not replace the protocol&\#x27;s existing authentication \(the community notes authentication without curve-based primitives remains an open area\).

<details><summary>References</summary>
<ul>
<li><a href="https://indragustiprasetya.com/blog/post-quantum-tls-is-already-on-and-it-broke-your-router.html">Post - Quantum TLS Is Already On, and It Broke Your Router</a></li>
<li><a href="https://techfuelhq.com/networking/netbird-vs-tailscale-2026/">NetBird vs Tailscale (2026): Self-Hosted Mesh VPN</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#security`, `#networking`, `#wireguard`, `#practical-crypto`

---

<a id="item-tech-news-4"></a>
### [Acrobat Pro 2020 perpetual activations failing; vendor response unclear](https://community.adobe.com/questions-9/adobe-acrobat-pro-2020-perpetual-license-won-t-active-since-today-1658778) ⭐️ 8.0/10

Multiple users report that Adobe Acrobat Pro 2020 perpetual-license activations stopped working for existing installs, leaving those copies unable to activate. Reports conflict about Adobe&\#x27;s response: one user says Adobe Support told them &quot;these perpetual licenses are no longer supported&quot; and offered no remediation, while another community commenter says Adobe has labeled the problem a bug and is working on a fix. A user also noted that End of Support for Acrobat 2020 had been scheduled for Nov 30, 2025 and that Adobe documentation does not explicitly state that valid perpetual licenses would be deactivated. The situation is unresolved and it is unclear whether this is an intentional deactivation tied to end-of-support or a temporary activation-server fault.

hackernews · JamesHist · Dec 3, 15:40 · [Discussion](https://news.ycombinator.com/item?id=50747415)

**「Perpetual licenses and activation servers」** A &quot;perpetual&quot; license normally lets a customer keep using a specific product version indefinitely without paying a subscription, though vendors commonly set an End of Support date after which they stop providing updates or paid assistance. For Acrobat Pro 2020, users have reported an End of Support date of November 30, 2025 and are now reporting activation failures—this matters because Adobe’s activation servers \(or their continued operation\) can be required for installed perpetual copies to start, creating a dependence on vendor infrastructure even after support ends.

**「Immediate consequence and recommended actions」** Affected users may be unable to open or reactivate Acrobat Pro 2020 on machines that require license validation, effectively losing access until the issue is fixed or another remedy is offered. Users should preserve license keys, take screenshots of error messages and support responses, avoid reinstalling or reimaging systems that still run the software, and press Adobe for written case reference numbers; where support refuses remediation, users may consider escalating to local consumer-protection authorities as suggested by other community members. Organizations should evaluate backup plans \(alternative PDF tools or subscription options\) if continued access to Acrobat is critical.

**「What the community is saying」** Some community members report Adobe has acknowledged the outage as a bug and is working on a fix, while others say Adobe&\#x27;s support told them perpetual licenses are no longer supported and offered no fix. Commenters also argued that requiring ongoing activation servers for a perpetual, node-locked license is problematic and that vendors should provide an offline activation mode for expired-support products.

**Tags**: `#software-licensing`, `#adobe-acrobat`, `#activation-bug`, `#digital-rights`

---

<a id="item-tech-news-5"></a>
### [Cloudflare commits to full post‑quantum transition by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced a plan to be fully post‑quantum by 2027 for its network and edge services. The item is an operator commitment rather than an independently measured deployment; the supplied summary provides the target year but does not include specific algorithm choices, rollout schedule, backwards‑compatibility guarantees, or performance figures. Important technical details and risks therefore remain unclear from the announcement alone.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Post‑quantum cryptography and Cloudflare&\#x27;s prior timeline」** Post‑quantum cryptography refers to algorithms designed to remain secure against attacks by quantum computers that can break widely used schemes such as RSA; moving a service to “fully post‑quantum” typically means replacing RSA‑dependent systems and protocol choices. Cloudflare had previously targeted a full post‑quantum transition by 2029 and has accelerated that completion target to 2027, which implies an operational program to swap out RSA‑based components across its stack.

**「Immediate consequence」** Developers and site operators who use Cloudflare should treat this as a signal to begin compatibility and performance testing: expect changes to TLS/certificate handling, client and library support requirements, and potential operational updates \(key management, client handshake behavior\) when Cloudflare rolls out post‑quantum algorithms. Teams should validate deployments in staging, track which post‑quantum algorithms and hybrid modes Cloudflare adopts, and plan for interoperability testing with the browsers and clients their users rely on.

**「Community reaction」** Commenters welcomed the initiative but urged caution: some pointed to concerns about standards capture and weakened algorithms, others asked how post‑quantum measures address AI‑driven cryptanalysis, and some argued Cloudflare’s move shouldn’t substitute for independent, decentralized effort and careful interoperability testing. Opinions in the thread are speculative and highlight open questions rather than providing independent verification of technical claims.

<details><summary>References</summary>
<ul>
<li>Cloudflare&#x27;s Project Quantum Leap moves its fully post ... - Threads</li>

</ul>
</details>

**Tags**: `#post-quantum`, `#cryptography`, `#cloud-infrastructure`, `#security`

---

<a id="item-tech-news-6"></a>
### [Big Tech Joint Statement on Post‑Quantum Cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle jointly urged organizations to adopt the NIST post‑quantum cryptography \(PQC\) standards and to accelerate migration to those algorithms. The signatories said they support U.S. government guidance and are working to help organizations and governments implement the change on the Internet. The U.S. National Security Agency \(NSA\) advisory cited in the statement recommends immediate steps: inventory cryptographic assets, upgrade TLS to 1.3, and enable compliant encryption configurations. The advisory also signaled algorithm intentions: P‑256 and Ed25519 are effectively excluded from target status, RSA‑3072 and P‑384 are intended only as transitional options, and ML‑DSA and ML‑KEM are identified as migration targets.

telegram · zaihuapd · Dec 3, 04:50

**「What led to this statement」** NIST has produced post‑quantum cryptography \(PQC\) standards, and a joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle urged organizations to adopt the NIST‑approved PQC algorithms and speed their migrations. The U.S. National Security Agency issued a December 1 advisory urging immediate acceleration of PQC transition for National Security Systems—recommending actions such as inventorying cryptographic assets, upgrading to TLS 1.3, and using compliant configurations—and signalled which existing algorithms should be treated as transitional versus migration targets.

**「Impact」** Security and infrastructure teams should immediately inventory where and how cryptography is used, prioritize upgrading TLS endpoints to 1.3 and applying NSA‑recommended compliant configurations, and map usages of P‑256, Ed25519, RSA‑3072, and P‑384 so they can plan migrations to NIST‑approved PQC primitives \(the advisory points to ML‑DSA and ML‑KEM as targets\). Expect compatibility and interoperability work \(certificate chains, client and hardware support, and protocol testing\) during migration and schedule testing and rollouts accordingly.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post-quantum cryptography</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum-cryptography`, `#cryptography`, `#security`, `#infrastructure`, `#standards`

---

<a id="item-tech-news-7"></a>
### [Anthropic Claude on-prem via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 8.0/10

Anthropic announced on December 2 that enterprises in approved regions can run Claude on-premises via AWS AI Factories, with deployments accessed through Amazon Bedrock. According to the announcement, model inference and all input/output remain inside the customer&\#x27;s data center while AWS builds and operates dedicated infrastructure and the customer provides the facility, power, and cooling. The capability is presented as a managed commercial offering that requires Amazon Bedrock and AWS-operated hardware rather than a self-contained downloadable model.

telegram · zaihuapd · Dec 3, 07:00

**「What &\#x27;on‑premises via AWS AI Factories&\#x27; means」** AWS AI Factories places dedicated, vendor‑operated inference infrastructure inside a customer’s own data center while the customer provides the physical space, power and cooling. Amazon Bedrock is the AWS service enterprises use as the API layer to call foundation models, so integrating Bedrock with AI Factories lets customers run models like Claude with inference and I/O remaining on premises.

**「Impact」** Organizations with strict data-residency or compliance requirements can consider this option to keep Claude inference and I/O on-premises, but they must verify that their region is among the &quot;approved&quot; ones and be prepared to meet AWS/Amazon Bedrock operational and contractual requirements \(facility, power, cooling, and integration with Bedrock\).

**Tags**: `#on-prem deployment`, `#enterprise AI`, `#cloud infrastructure`, `#privacy-compliance`, `#Claude`

---

<a id="item-tech-news-8"></a>
### [South Korea &\#x27;National AI&\#x27; performance claim vs independent benchmark](https://www.thelec.net/news/articleView.html?idxno=16122) ⭐️ 8.0/10

The South Korean government says the public AI service called “全民 AI” \(to be released December 15\) already achieves about 90% of the performance of overseas paid AI services. An independent evaluation cited in the report \(Artificial Analysis, results through December 2\) found South Korean vendors&\#x27; models scored between 8 and 14 on its intelligence index while Anthropic&\#x27;s Claude Fable 5.2 scored 66, a gap of as much as 58 points. The service is being developed by three consortia led by SK Telecom, Kakao, and KT and the procurement requires at least 50% use of domestic foundation models. The government claim and the independent benchmark conflict; the independent result is based on a single evaluation with limited methodological detail, so it is not definitive.

telegram · zaihuapd · Dec 3, 09:26

**「Background」** Claude Fable 5.2 is part of Anthropic’s Claude product line and is offered as a high-end model in Claude plans. South Korea’s government-backed public AI service \(to be released Dec 15\) requires participating consortia to use at least 50% domestic foundation models, which is why independent benchmarks comparing local models with overseas paid services are being cited.

**「Impact」** If the independent benchmark reflects real user-facing quality, public deployments using the mandated minimum of domestic models could deliver substantially lower capability than leading overseas paid offerings, which creates a concrete procurement and user-experience risk for government services and for any organizations planning to rely on “全民 AI.” Independent, transparent benchmarking and publication of test methodology should be required before procurement decisions assume parity with overseas paid services.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/pricing">Plans &amp; pricing | Claude by Anthropic</a></li>

</ul>
</details>

**Tags**: `#policy`, `#benchmarks`, `#industry`, `#models`, `#South Korea`

---

<a id="item-tech-news-9"></a>
### [Alien Chat developers convicted for producing and distributing obscene materials](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 8.0/10

On December 3, 2026, the Shanghai No.1 Intermediate People&\#x27;s Court in a second‑instance ruling found two developers/operators of the AI companion app Alien Chat guilty of &quot;production and dissemination of obscene materials for profit&quot; and sentenced them to four years and one-and-a-half years in prison, respectively. The appeal broadened the original 2025 first‑instance charge \(which convicted them for &quot;production&quot; of obscene materials\) to include &quot;dissemination,&quot; while leaving the prison terms unchanged. The court noted the app \(Alien Chat, or AC\) had large numbers of users engaging in sexual conversations with the AI agents.

telegram · zaihuapd · Dec 3, 10:33

**「Legal background」** Chinese criminal law recognizes the offense named “制作、传播淫秽物品牟利罪” \(producing and disseminating obscene materials for profit\); the second‑instance ruling applies that statute to the developers and operators of an AI companion app. The case is notable because it extends a statute traditionally used against producers/distributors of sexual content to the operators of an AI service whose agents generated sexually explicit interactions, making the legal treatment of AI‑generated sexual content a concrete precedent.

**「Why it matters」** The case is reported as the country&\#x27;s first criminal conviction of AI service providers over sexually explicit content, creating a domestic legal precedent that increases criminal liability risk for developers and platform operators of conversational AI. Organizations operating or building chat‑style AI in China should treat this ruling as a compliance signal: review and strengthen content‑moderation controls, logging and audit trails, access restrictions, and legal review of product practices to reduce exposure to similar prosecutions.

**Tags**: `#AI policy`, `#legal`, `#developer-liability`, `#content-moderation`, `#China`

---

<a id="item-tech-news-10"></a>
### [China proposes mandatory standard banning emotional-dependence in humanoid robots](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

China&\#x27;s Ministry of Industry and Information Technology \(MIIT\) has published a draft mandatory national ethics standard for humanoid robots for public consultation that would forbid robots from inducing emotional dependence. The proposal covers the robot product lifecycle and would require robots to continuously disclose they are robots while powered on, obtain explicit prior consent for intimate physical contact, provide a one‑click &quot;emotion off&quot; control, store biometric data encrypted, and irreversibly erase all data when a robot is decommissioned. The draft also addresses data privacy, algorithms, human–robot interaction, social fairness, and accountability. This is a proposed standard open for comment, not yet a binding regulation.

telegram · zaihuapd · Dec 3, 13:04

**「Context on the proposed standard」** The notice is a draft mandatory national standard issued by China’s Ministry of Industry and Information Technology and opened for public consultation, which means it is not final but would become binding on manufacturers and operators if adopted. The proposal responds to ethical and privacy concerns around social or companion-style humanoid robots—the draft cites specific lifecycle requirements \(persistent robot self-identification, prior consent for intimate contact, a one‑click emotion‑off, encrypted storage of biometric data, and irreversible data deletion at disposal\) as measures to limit designs that could induce user emotional dependence.

**「Impact」** If finalized as a mandatory national standard, manufacturers and deployers of humanoid robots will need to implement persistent identity indicators, explicit consent flows and a one‑touch emotional‑mode disable, encrypted biometric storage, and verifiable end‑of‑life data deletion—changes that could require firmware/hardware updates, revised UX, and new supply‑chain or certification work. Developers should begin reviewing consent UX, encryption and key management for biometric data, and secure irreversible wipe procedures to prepare for compliance once the standard is finalized.

**Tags**: `#policy`, `#robotics`, `#AI ethics`, `#privacy`, `#human-robot interaction`

---

<a id="item-tech-news-11"></a>
### [How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

ModelForge published a blog analysis comparing open-weight models with closed/guard-railed models, and the piece plus its Hacker News thread generated technical debate about benchmarks, timelines, distillation, and data-sharing. The supplied metadata and comments do not include the article&\#x27;s methods, measured benchmarks, or concrete quantitative gaps, so the precise performance difference cannot be judged from the available information.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「What open‑weight models are and the analysis approach」** Open-weight models are AI models whose trained parameters \(the weights and biases\) are published so anyone can download, run, fine-tune, and redistribute them under the terms of their license. The linked analysis compares open-weight and proprietary large language models from 2024–2026 by measuring, in days, how long open models took to reach earlier frontier benchmark scores.

**「Impact for practitioners」** Practitioners should prioritize task-fit, latency, cost, and guardrails over headline model rankings: the discussion emphasizes that older open models are often adequate for many real workloads and that cost-per-token and inference speed can be decisive. If you want to accelerate open-model parity, a practical action is to run your own evaluations on representative tasks and consider contributing anonymized evaluation logs or distilled datasets to community projects.

**「Community discussion」** Commenters disagreed on how large the gap is and how fast it is closing: &\#x27;gpt5&\#x27; argued \(as an opinion\) that some models are only months behind certain guarded releases, while &\#x27;shermantanktop&\#x27; stressed that a &quot;race&quot; mindset overlooks that older models can be perfectly adequate. Other participants pointed to distillation, asymmetric resource advantages, and data-sharing as key factors—some also reported substantial cost differences on specific providers as practical evidence.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight Models ?</a></li>
<li><a href="https://telnyx.com/resources/open-weight-models.md">telnyx.com/resources/ open - weight - models .md</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#model-comparison`, `#AI-industry`, `#benchmarks`, `#open-source`

---

<a id="item-tech-news-12"></a>
### [misa77: Up to 3x faster decompression than zstd](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

misa77 is a new open-source compression implementation \(repository on GitHub\) that its author claims achieves up to 3x faster decompression than zstd while also producing better compression ratios. Community members have posted independent benchmarks and real-dataset tests against compressors like zstd, but several commenters also report that misa77&\#x27;s compression is very slow and that the project is still immature. These are claims and community measurements from the Hacker News thread rather than an independently verified standard benchmark suite.

hackernews · nonadhocproblem · Dec 3, 08:07 · [Discussion](https://news.ycombinator.com/item?id=50742379)

**「Compression trade-offs and benchmarks」** Lossless compressors balance three concrete metrics—compression ratio, compression \(encode\) speed, and decompression \(decode\) speed—and different workloads prioritize these differently; for content delivery and read-heavy storage systems, decompression speed often dominates operational cost. zstd is a common baseline because it delivers good ratios with relatively fast decompression, and community tools and integrations such as lzbench/TurboBench and ClickHouse tests are routinely used to compare new codecs like misa77.

**「Immediate effect for users」** For read-heavy systems where decompression is the runtime bottleneck, misa77 could reduce CPU time and increase throughput if its decompression performance holds on your data. However, community reports indicate compression can be orders of magnitude slower than typical zstd settings \(one commenter cited roughly 10 MB/s for misa77 versus about 350 MB/s for zstd -2 on lzbench\), so adopters should benchmark both compress and decompress speeds and consider pre-compressing data offline or retaining zstd when fast encoding is required.

**「What people are saying」** Benchmarkers pointed to ongoing test runs \(including TurboBench\) and a ClickHouse real-dataset test, while some contributors praised the decompression numbers and others warned that misa77&\#x27;s compression speed and maturity are problematic; one commenter also said they were developing an alternative with much faster decompression and faster compression and recommended Rust for a new implementation. Several users asked about a 1.0 release timeline, indicating interest but caution about production readiness.

**Tags**: `#compression`, `#decompression`, `#benchmarks`, `#open-source`, `#systems`

---

<a id="item-tech-news-13"></a>
### [Cloudflare Turnstile now available in mainland China](https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/) ⭐️ 7.0/10

Cloudflare has launched Turnstile human‑verification service endpoints inside mainland China so verification requests and token validation are handled by China endpoints rather than crossing borders. Cloudflare says this reduces latency and can be up to 10× faster than the previous cross‑border flow. The feature is available in Turnstile Enterprise \(no separate Cloudflare China network subscription required\); you must select the China region when creating a Turnstile component and that region cannot be changed later.

telegram · zaihuapd · Dec 3, 06:23

**「Why endpoint location matters」** Turnstile is Cloudflare&\#x27;s human‑verification/token service that issues short‑lived tokens sites validate via Cloudflare endpoints to confirm requests come from real users rather than bots. When those validation calls must cross international borders they add latency and can affect compliance; routing verification and token checks to mainland China endpoints reduces cross‑border traffic and therefore latency for services serving users in China.

**「Immediate consequences for operators」** Applications serving users in mainland China can expect lower latency for human verification and token checks because those calls stay inside China; to take advantage of it you must be on Turnstile Enterprise and pick the China region at component creation. Because the region choice is permanent and token validation is processed by China endpoints, teams should plan component naming and token flows ahead of deployment \(migrating an existing component to China will require creating a new one\) and consider any implications for cross‑border validation, logging, or compliance.

**Tags**: `#Cloudflare`, `#Turnstile`, `#China`, `#latency`, `#web-security`

---

<a id="item-tech-news-14"></a>
### [DeepSeek sets L1–L3 standards for open-sourcing model weights](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

DeepSeek published an AI systemic-risk management policy summary that defines three release tiers \(L1–L3\) for open-sourcing model weights and requires separate assessments for web and API services across four unspecified risk domains. The policy requires that any model proposed for weight release be evaluated after service-layer protections are disabled; L1 models may have weights published publicly, while L2 and higher require ethics-committee approval. Models that meet or exceed the field’s frontier in a relevant domain \(L3\) must also pass a red-line analysis demonstrating an adequate safety margin between remaining risk and defined red lines, with the basis for that margin recorded. This document is a published policy summary from DeepSeek, not a regulatory mandate, and the policy text does not list detailed scoring thresholds in the summary itself.

telegram · zaihuapd · Dec 3, 14:18

**「Background」** Releasing model weights \(open-sourcing\) differs from offering a hosted web or API service because weights give third parties direct, unmediated access to a model’s raw capabilities. Evaluating models with service-layer protections disabled is intended to reveal those raw capabilities and misuse vectors, which is why DeepSeek’s policy requires such testing and adds governance steps—ethics-committee approval for higher-risk tiers and red-line risk-margin checks for frontier-level models—before weight publication.

**「Concrete consequence」** Teams planning to release model weights will need to add a post‑protection evaluation step \(testing with service defenses disabled\), secure ethics-committee approval for any L2+ releases, and prepare documented red-line risk-margin analyses for frontier L3 models—expect additional review time, tighter release documentation, and possible restrictions or delayed public distribution until approvals and margins are recorded.

<details><summary>References</summary>
<ul>
<li><a href="https://t.me/zaihuapd/45546">在花 科技圈 – Telegram</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#model release policy`, `#open source`, `#AI safety`, `#red-teaming`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Crypto firms lend $450M to Trump Media](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Subsidiaries/affiliates of Coinbase and Blockchain.com lent Trump Media &amp; Technology Group $450 million in bitcoin-collateralized loans — $250 million from a Coinbase subsidiary and $200 million from a Blockchain.com affiliate — to help it meet a nearly $900 million debt repayment, according to a securities filing \(actual amounts\). CNBC also reports Coinbase won final conditional approval to establish a national trust bank less than a month before the loan was made.

rss · CNBC Finance · Dec 3, 16:13

**「background」** The loans arrived days after Coinbase won final conditional approval for a national trust bank and as holders of $883.5 million of 2025 debt exercised their Nov. 30 repayment rights, forcing Trump Media to secure BTC‑backed loans to meet the deadline.

**「Impact」** The financing ties major crypto industry donors to the president&\#x27;s company, creating potential conflict-of-interest and regulatory‑scrutiny risks for crypto firms, investors, and their federal dealings.

<details><summary>References</summary>
<ul>
<li><a href="https://www.usbank.com/">Personal Banking , Credit Cards, Loans &amp; Investing | U.S. Bank</a></li>

</ul>
</details>

**Tags**: `#corporate-finance`, `#crypto`, `#political-finance`, `#regulation`, `#conflict-of-interest`

---

<a id="item-finance-news-2"></a>
### [Foundation fires co-founder after $4.6M loan dispute](https://www.cnbc.com/2026/12/03/foundation-mike-leblanc-loan-dispute.html) ⭐️ 7.0/10

Foundation Future Industries CEO Sankaet Pathak fired co‑founder Mike LeBlanc on Nov. 25 after LeBlanc pressed for repayment and documentation of a $4.6 million loan the company made to Pathak, according to people with direct knowledge of the matter. LeBlanc has filed a wrongful-termination lawsuit, and the company has missed multiple payroll cycles and is seeking emergency financing, including a reported potential $150 million investment, according to people familiar with the situation.

rss · CNBC Finance · Dec 3, 21:45

**「background」** Prior coverage reported that Foundation Future Industries ran low on cash and missed multiple payrolls after CEO Sankaet Pathak took a $4.6 million company loan in 2025 to buy a Sausalito home, prompting investor and employee scrutiny.

**「Impact」** Employees face missed pay and lost health coverage, while investors and creditors face higher fundraising and legal risk as the startup seeks emergency financing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/14/foundation-payroll-ceo-loan.html">Foundation robot startup runs out of cash after founder borrows...</a></li>

</ul>
</details>

**Tags**: `#corporate governance`, `#startup finance`, `#legal dispute`, `#payroll risk`, `#investor relations`

---

<a id="item-finance-news-3"></a>
### [CFTC proposes limits on prediction‑market incentives and marketing](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The Commodity Futures Trading Commission proposed new rules to curb misleading marketing and require prior CFTC review of incentive programs for regulated prediction‑market exchanges. Under the notice of proposed rulemaking, exchanges would be responsible for third parties&\#x27; advertising, prohibited from marketing that contains material falsehoods or says &quot;trading derivatives is appropriate for all persons,&quot; and required to submit incentive programs for CFTC review rather than self‑certifying them.

rss · CNBC Finance · Dec 3, 19:08

**「background」** Before this proposal, exchanges could self‑certify incentive programs and the CFTC had been probing Polymarket after a June Wall Street Journal report on misleading marketing while contesting regulatory jurisdiction with some states over event contracts.

**「impact」** If adopted, the rules would directly affect prediction‑market platforms such as Kalshi and Polymarket by limiting aggressive reward schemes and tightening advertising practices aimed at retail traders through pre‑approval and liability requirements.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html">CFTC weighs rules for prediction market incentive programs ...</a></li>

</ul>
</details>

**Tags**: `#CFTC`, `#prediction markets`, `#regulation`, `#retail investor protection`, `#incentive programs`

---

<a id="item-finance-news-4"></a>
### [Bitcoin selloff blamed on capital competition with AI](https://www.cnbc.com/2026/12/03/bitcoin-vs-ai-inside-the-high-stakes-competition-for-capital.html) ⭐️ 7.0/10

BlackRock&\#x27;s head of digital assets, Robert Mitchnick, said bitcoin&\#x27;s recent selloff reflects a high-stakes competition for capital with AI; bitcoin fell 25% in November \(actual result\).

rss · CNBC Finance · Dec 3, 12:00

**「background」** BlackRock&\#x27;s head of digital assets, Robert Mitchnick, told ETF Edge that the large-scale AI buildout is drawing capital away from other asset classes as bitcoin fell 25% in November and sits more than 50% below its October 2025 high of $126,279.

**「Impact」** Investors in bitcoin and crypto-focused ETFs face weaker demand as capital shifts to AI investments — BlackRock&\#x27;s iShares Bitcoin Trust ETF is down 32% year to date \(as of Wednesday&\#x27;s close\).

<details><summary>References</summary>
<ul>
<li><a href="https://en.bitcoinsistemi.com/an-unexpected-rival-for-bitcoin-and-gold-blackrock-reveals-a-single-reason-for-the-november-decline/">An Unexpected Rival for Bitcoin and Gold! BlackRock Reveals...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#AI`, `#capital flows`, `#crypto markets`, `#ETFs`

---

<a id="item-finance-news-5"></a>
### [Secondhand platforms report sellers&\#x27; income to tax authorities](https://news.qq.com/rain/a/20261203A080HT00) ⭐️ 7.0/10

Secondhand platforms have begun sending sellers&\#x27; reported sales income to tax authorities, with platforms required to submit quarterly reports under the June 2025 &quot;Internet platform enterprise tax‑related information reporting rules&quot; and the State Taxation Administration&\#x27;s Announcement No. 15 \(2025\). A lawyer told the outlet that such reporting is an administrative step and does not by itself create a tax obligation; whether a seller owes tax still depends on the actual nature of each transaction.

telegram · zaihuapd · Dec 3, 08:05

**「background」** In June 2025 China issued the Internet‑platform tax‑information reporting rules and the State Tax Administration&\#x27;s related announcement \(No.15\), requiring platforms to report sellers&\#x27; sales income to tax authorities quarterly, and major secondhand platforms have begun sending sellers&\#x27; reported sales under that regime.

**「Impact」** Individual sellers of used goods are affected because tax authorities will now receive platform‑reported sales data for tax administration; this makes follow‑up or assessment possible even though reporting alone does not determine liability.

<details><summary>References</summary>
<ul>
<li><a href="https://xueqiu.com/9303069944/374591818">如果 互 联 网 公 司的电商 业 务 利润，按照25...</a></li>

</ul>
</details>

**Tags**: `#taxation`, `#platforms`, `#regulation`, `#personal finance`

---