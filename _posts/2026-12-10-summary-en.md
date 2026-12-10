---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 43 items, 24 important content pieces were selected

---

**Technology News**
1. [Safe AI Act draft could restrict open-weight model publication](#item-tech-news-1) ⭐️ 8.0/10
2. [.NET Framework RCE on IIS](#item-tech-news-2) ⭐️ 8.0/10
3. [Backblaze customer found pixel sending filenames to LinkedIn](#item-tech-news-3) ⭐️ 8.0/10
4. [Lawsuit alleges Amodei approved torrenting 5M LibGen books](#item-tech-news-4) ⭐️ 8.0/10
5. [Meta&\#x27;s Universal Brain Model on GitHub](#item-tech-news-5) ⭐️ 8.0/10
6. [HashiCorp: Unauthorized access to HCP Terraform](#item-tech-news-6) ⭐️ 8.0/10
7. [Datasette plugin runs local Qwen models via llama-server](#item-tech-news-7) ⭐️ 8.0/10
8. [VLSI 2026: TSMC A16, Intel 18A‑P, Samsung SF2P](#item-tech-news-8) ⭐️ 8.0/10
9. [OpenAI textGrain watermarking for GPT-5.4](#item-tech-news-9) ⭐️ 8.0/10
10. [Kimi K3.1 Pro vs Claude Mythos 5 on AISI cyber ranges](#item-tech-news-10) ⭐️ 7.0/10
11. [Theta — weight-space VAE for neural network weights](#item-tech-news-11) ⭐️ 7.0/10
12. [Don&\#x27;t let the NSA pick internet cryptography](#item-tech-news-12) ⭐️ 7.0/10
13. [Greg Kroah-Hartman: 2026 Linux security fixes +500%](#item-tech-news-13) ⭐️ 7.0/10
14. [Apple appeals €1.84B EU antitrust fine](#item-tech-news-14) ⭐️ 7.0/10
15. [OpenAI: ChatGPT uses 0.97 ml water per query \(data-center\)](#item-tech-news-15) ⭐️ 7.0/10
16. [App Store 2026: ChatGPT, Gemini Top Free iPhone Apps](#item-tech-news-16) ⭐️ 7.0/10
17. [Google AI Ultra opens Gemini 4 to third‑party coding agents \(pilot\)](#item-tech-news-17) ⭐️ 7.0/10
18. [OpenAI adds ChatGPT violence interventions](#item-tech-news-18) ⭐️ 7.0/10

**Financial News**
1. [Fed raises federal funds target to 4.00–4.25%](#item-finance-news-1) ⭐️ 9.0/10
2. [Top CEOs to join White House AI security roundtable](#item-finance-news-2) ⭐️ 8.0/10
3. [Bloomberg: Contract NAND Prices Fall, AI-driven Memory &\#x27;Supercycle&\#x27; Shows Cracks](#item-finance-news-3) ⭐️ 8.0/10
4. [NVIDIA files delayed 10‑Q; CEO Huang’s base pay cut to $1](#item-finance-news-4) ⭐️ 8.0/10
5. [Gundlach warns of widening bank-loan spreads after Fed hike](#item-finance-news-5) ⭐️ 7.0/10
6. [HKEX to cancel Evergrande Auto listing from 14 Dec 2026](#item-finance-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Safe AI Act draft could restrict open-weight model publication](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) ⭐️ 8.0/10

A draft U.S. bill \(linked PDF titled the Safe AI Act\) would impose strict liability on developers of so‑called &quot;frontier&quot; models and adopts a very broad definition of &quot;artificial intelligence.&quot; Section 802\(a\)\(2\) of the draft says a developer of a frontier model &quot;shall be liable, regardless of the degree of care exercised, for all reasonably foreseeable injuries&quot; caused by the model in many downstream uses. If enacted, those provisions could materially restrict the publication and distribution of open‑weight models and make open‑source model releases legally risky for U.S. developers and projects.

hackernews · freakynit · Dec 10, 04:24 · [Discussion](https://news.ycombinator.com/item?id=50833479)

**「Prerequisite concept」** In policy discussions, a &\#x27;frontier&\#x27; model usually denotes a very high‑capability AI system singled out for extra oversight; a key practical distinction for this draft is whether a model&\#x27;s trained weights are published \(an &\#x27;open‑weight&\#x27; release\) or kept proprietary. Rules that attach liability or distribution limits to frontier models change the incentives around publishing weights because public weights enable third‑party deployment, fine‑tuning, and reuse, which regulators may wish to control.

**「Concrete consequence for developers and projects」** Developers and organizations that publish model weights could face strict liability for foreseeable harms even when users or intermediaries deploy or fine‑tune those weights, creating strong incentives to withhold weights, add access controls, or relocate development outside U.S. jurisdiction. The bill&\#x27;s broad definition of AI would increase compliance uncertainty and could pull ordinary software and research into regulatory scope, so teams should monitor the proposal, seek legal advice, and review licensing and distribution practices if they publish models.

**「Notable points from discussion」** Commenters highlighted the quoted Section 802\(a\)\(2\) strict‑liability language and warned the draft&\#x27;s expansive AI definition would sweep in many programs; several argued the result would chill U.S. open‑weights while advantaging offshore model labs. One commenter also suggested the Hacker News title framed the bill narrowly and recommended a clearer headline about federal oversight of &quot;frontier artificial intelligence.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://www.homedepot.com/b/Tools-Safety-Security-Safes/N-5yc1vZc2b1">Safes - The Home Depot</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#regulation`, `#open-source`, `#liability`, `#frontier-models`

---

<a id="item-tech-news-2"></a>
### [.NET Framework RCE on IIS](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

A critical unauthenticated remote-code-execution vulnerability has been reported in the legacy .NET Framework/ASP.NET when hosted on IIS; reports state this issue does not affect .NET Core or .NET 5+. Community reports describe active probes against internet-facing IIS servers and at least some incidents of compromise, while public reporting about exploitation has been mixed. Operators of Windows web servers running the older .NET Framework should treat exposed IIS sites as high risk until vendors publish and operators apply fixes or accepted mitigations.

hackernews · testemailfordg2 · Dec 9, 21:03 · [Discussion](https://news.ycombinator.com/item?id=50828804)

**「Technical background」** IIS-hosted ASP.NET applications run on the legacy .NET Framework runtime, whose server-side request parsing and runtime-compilation pipeline can be reached directly over HTTP; a flaw in that pipeline can let an unauthenticated HTTP request trigger execution of arbitrary code on the server. Microsoft has published an advisory and released updates for CVE-2026-142748 \(NemesIIS\) addressing the issue, which specifically affects .NET Framework/ASP.NET on IIS and does not apply to .NET Core/.NET 5 and later.

**「Immediate consequence and recommended actions」** Web operators running IIS with the legacy .NET Framework are at concrete risk of unauthenticated RCE and should immediately inventory servers for sites using the .NET Framework, remove or disable the framework from any sites that do not need it \(the IIS default website can enable the runtime by default\), and isolate suspected compromised hosts. If a vendor patch is available, apply it immediately; if no patch is available, put compensating controls in place such as restricting public access to affected endpoints, enabling or tuning a WAF to block exploitation attempts, increasing log and endpoint monitoring for post-exploitation activity, and preparing incident-response containment steps. Note that applications running on .NET Core/.NET 5+ are reported not to be affected, so migration reduces exposure but is a longer-term effort.

**「What community reports say」** Some practitioners report being probed or hit in the wild and note that IIS&\#x27;s default site can unintentionally expose the legacy framework; others point out conflicting notices about exploitation \(one public page reportedly said no exploitation as of December 8 while other sources were reported as saying active exploitation is occurring\). Several commenters recommend managed WAFs or moving to managed services as practical ways to transfer or mitigate operational risk.

<details><summary>References</summary>
<ul>
<li>Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request</li>
<li>NemesIIS (CVE-2026-142748) FAQ: IIS and ASP.NET RCE</li>

</ul>
</details>

**Tags**: `#security`, `#dotnet`, `#rce`, `#iis`, `#incident-response`

---

<a id="item-tech-news-3"></a>
### [Backblaze customer found pixel sending filenames to LinkedIn](https://arstechnica.com/information-technology/2026/12/backblaze-customer-found-a-tracking-pixel-that-sent-user-file-names-to-linkedin/) ⭐️ 8.0/10

A Backblaze customer reported finding a tracking pixel that allegedly transmitted user file names to LinkedIn, a story that was reported by Ars Technica and discussed on Hacker News. The published accounts describe filenames being observed in data sent to a LinkedIn endpoint, but the technical scope—whether the pixel was included in the web UI, in backup clients, which accounts or pages were affected, and whether file contents \(not just names\) were exposed—has not been independently verified or widely documented.

hackernews · mikestew · Dec 9, 21:12 · [Discussion](https://news.ycombinator.com/item?id=50828924)

**「Background」** A tracking pixel is a tiny web asset \(typically an image or fetch request\) embedded in a page or interface that can notify a third‑party endpoint when it is loaded and transmit metadata such as identifiers or filenames. Ars Technica reported that Backblaze has previously shared file names with third parties, and that a company spokesperson said Backblaze removed the third‑party tracking tool and will post updates on a Reddit thread as its review continues.

**「Practical consequence and recommended actions」** Because the report indicates filenames may have been shared with a third party, affected users and administrators should assume metadata exposure is possible and take immediate precautions: review Backblaze account activity and sharing links, check telemetry and privacy settings, avoid including sensitive information in filenames, and contact Backblaze for a statement and remediation timeline. Users who require higher assurance can temporarily suspend backups or move to a storage workflow that separates client-side encryption or uses object storage directly \(examples discussed by the community include using Backblaze B2 as dumb storage with tools like restic\), until the vendor clarifies scope and fixes any tracking.

**「What commenters are saying」** Hacker News commenters expressed alarm and cited common web third‑party asset loading \(for example, licdn.com\), suggested switching to client-side encrypted or ‘dumb storage’ approaches such as restic, and some said they plan to migrate from Backblaze for privacy or cost reasons. These are user opinions and migration plans rather than independent confirmations of how widespread the tracking was.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/information-technology/2026/12/backblaze-customer-found-a-tracking-pixel-that-sent-user-file-names-to-linkedin/">Backblaze customer found a tracking pixel that sent user file names ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#backups`, `#telemetry`, `#third-party-tracking`

---

<a id="item-tech-news-4"></a>
### [Lawsuit alleges Amodei approved torrenting 5M LibGen books](https://twitter.com/i/trending/2130681329087906197) ⭐️ 8.0/10

Lawsuit filings circulating on social media allege that Dario Amodei approved torrenting approximately five million books from Library Genesis \(LibGen\) for use in building AI training datasets. The claim appears in recent court filings and has been shared widely online, but the allegation is currently unverified and remains a claim in pleadings rather than an independently confirmed fact. Commenters have noted uncertainty about timing and employer attribution, saying the activity is described as occurring while Amodei worked at OpenAI though he is now Anthropic’s CEO.

hackernews · bigwheels · Dec 9, 18:43 · [Discussion](https://news.ycombinator.com/item?id=50826766)

**「Background」** Dario Gabriele Amodei is an American AI entrepreneur and researcher who co‑founded and leads Anthropic, the company behind the Claude large language models. Allegations about approving mass torrenting of books are relevant because they touch on how large language models obtain training data and the legal and ethical questions around copying copyrighted works for model training.

**「Immediate practical consequence」** Because the allegation is part of active litigation, the named individuals and organizations could face civil discovery and legal exposure if the filings are substantiated; organizations that train or deploy large language models should treat this as a prompt to audit dataset provenance, document licensing, and consult legal counsel about potential copyright risk. The filings themselves do not prove liability, but they create a concrete compliance and reputational risk that affected parties should address.

**「What commentators focused on」** Discussion emphasized accuracy of labeling \(some argued it is misleading to call Amodei “Anthropic CEO” for conduct that reportedly occurred at OpenAI\), debated the broader merits of copyright rules, and raised questions about whether individuals could be held personally liable; one commenter also posted a link to the underlying PDF circulated on torrentfreak. These are opinions and references from social threads, not independent verification of the filings’ claims.

<details><summary>References</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/Dario_Amodei">Dario Amodei - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#legal`, `#ai-datasets`, `#copyright`, `#industry-news`, `#ethics`

---

<a id="item-tech-news-5"></a>
### [Meta&\#x27;s Universal Brain Model on GitHub](https://github.com/facebookresearch/universal-brain) ⭐️ 8.0/10

Meta Research published a GitHub repository for a &quot;Universal Brain Model&quot; that the authors describe as a single encoder trained to work across five different brain-device modalities and trained on 113,000 hours of data. The repository is an announced release \(a public code/data claim\) rather than an independently verified result; the public materials and claims currently lack independently cited performance benchmarks, detailed methods in this summary, and explicit discussion of consent/ethical governance.

hackernews · wondersky · Dec 10, 02:39 · [Discussion](https://news.ycombinator.com/item?id=50832741)

**「Cross-device neuro-AI and input-layer design」** Neuro-AI systems are typically trained per recording modality, so combining modalities requires aligning very different signal types; Meta&\#x27;s repository implements that approach by giving each device \(EEG, MEG, intracranial EEG, fMRI and fNIRS\) its own input layer that feeds a shared encoder. The codebase is accompanied by an evaluation benchmark \(NeuralBench\) and practical requirements—such as recent Python and Meta &\#x27;neuroai&\#x27; packages—and includes device-specific details \(for example, building the iEEG input layer fetches MNE&\#x27;s fsaverage template\).

**「Impact」** Because the project is posted on GitHub, researchers and developers can inspect the code and reported training scale, which enables replication attempts and technical scrutiny; organisations building brain–computer interfaces should verify cross-device generalization, calibration requirements, and dataset consent before adopting the claimed encoder. 

**「Community discussion」** Comments reflect a mix of concern and curiosity: some users express safety and ethical unease about Meta working on large-scale neurotech, others ask whether consumer-grade hardware can capture signals the model needs, and a few focus on technical details called out in the repo \(for example, a scaling/ablation section\). These are opinions from public discussion and do not substitute for independent validation of the repository&\#x27;s claims.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/facebookresearch/universal-brain">GitHub - facebookresearch / universal - brain : Universal Brain Model ...</a></li>
<li><a href="https://huggingface.co/facebook/universal-brain-tiny">facebook/ universal - brain -tiny · Hugging Face</a></li>
<li><a href="https://aidemos.atmeta.com/universal-brain/blog/">Universal Brain Model | Meta FAIR</a></li>

</ul>
</details>

**Tags**: `#neurotech`, `#machine-learning`, `#ai-research`, `#brain-computer-interface`, `#datasets`

---

<a id="item-tech-news-6"></a>
### [HashiCorp: Unauthorized access to HCP Terraform](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) ⭐️ 8.0/10

HashiCorp reports unauthorized access to HCP Terraform, its managed Terraform service. Community reports say Terraform Cloud operations were suspended and customers were unable to run terraform applies, and many teams are urgently rotating secrets and exporting or migrating state. The available reports do not supply definitive, independently verified details about which stored data \(for example statefiles, Terraform variables, or OIDC/trust configurations\) were exfiltrated or how long access persisted.

hackernews · jbrunclik · Dec 9, 17:01 · [Discussion](https://news.ycombinator.com/item?id=50825254)

**「Background」** Terraform is HashiCorp&\#x27;s infrastructure-as-code tool for declaring and provisioning cloud resources. HashiCorp offers hosted services \(HCP / Terraform Cloud\) that run Terraform workflows and centrally manage remote state, variables, and integrations, so access to those services can expose stored state and configuration.

**「Immediate consequence and recommended action」** Affected operators should assume stored Terraform state and any variables in Terraform Cloud could be at risk and take immediate steps: rotate affected credentials and secrets, export and back up statefiles, and prepare to move state to an alternative backend or manage changes manually while Terraform Cloud operations remain suspended. The community reports that some customers are already migrating off Terraform Cloud and switching secrets providers as part of their incident response.

**「Community reaction」** Commenters criticized HashiCorp&\#x27;s handling of the incident, reporting they are leaving HCP and switching to self-hosted or alternative services \(examples named include Spacelift and AWS Secrets Manager\). Several users described operational pain from not being able to run applies and said they had been forced into emergency manual work and credential rotations.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.hashicorp.com/terraform">Terraform | HashiCorp Developer</a></li>

</ul>
</details>

**Tags**: `#security`, `#terraform`, `#cloud-infrastructure`, `#incident-response`, `#secrets-management`

---

<a id="item-tech-news-7"></a>
### [Datasette plugin runs local Qwen models via llama-server](https://simonwillison.net/2026/Dec/9/running-local-llms/) ⭐️ 8.0/10

A new Datasette plugin, datasette-llama-server, lets Datasette run local LLMs by launching a llama-server subprocess \(from llama.cpp\) and exposing those models to prompts via Datasette Agent. The author demonstrated the plugin running Qwen 3.5 4B \(2.7 GB\) and Qwen 4 35B-A3B \(58.8 GB\) to explore a database, answer questions, and build a custom dashboard using Datasette Apps; because the models are local, the workflow can run offline once the model files are installed. The demo used a Mac-specific packaging \(datasette-llama-server-mac\) and shows a uvx command that starts Datasette with datasette-apps, datasette-llama-server-mac, and datasette-agent. This post is a demonstration, so implementation details and limits \(performance, memory, cross-platform setup\) are not fully shown.

rss · Simon Willison · Dec 9, 23:56

**「Why this works」** Datasette is extensible with plugins and can route prompts to language models using Datasette Agent; llama-server \(from the llama.cpp ecosystem\) runs models locally as a subprocess so they can be queried without sending data to external services. Combining a local model server with Datasette lets users augment in-database exploration and apps with model-driven analysis while keeping data and inference on the host machine.

**「Concrete consequence」** Developers and analysts can run privacy-conscious, offline model-based analysis and UI components directly against SQLite datasets served by Datasette, but they must install the model files \(the demo used a 2.7 GB and a 58.8 GB Qwen model\) and use the appropriate platform plugin or build of llama-server \(the demo used datasette-llama-server-mac\), so expect storage, memory, and platform-compatibility considerations when adopting this setup.

**Tags**: `#local-llm`, `#datasette`, `#qwen`, `#llama.cpp`, `#data-analysis`

---

<a id="item-tech-news-8"></a>
### [VLSI 2026: TSMC A16, Intel 18A‑P, Samsung SF2P](https://newsletter.semianalysis.com/p/vlsi2026) ⭐️ 8.0/10

At VLSI 2026 the three leading foundries presented next-step GAA nanosheet updates: TSMC unveiled A16, its first “angstrom‑class” node slated for volume production in Q4 2026 and introducing Super Power Rail \(backside direct contacts, DBC\) with a split metal-stack power scheme \(examples shown split 19LM into ~15LM frontside and ~4LM backside\). Intel described 18A‑P keeping indirect PowerVia as the baseline but adding a backside source contact on its highest‑performance transistors and reported learnings from shipping Panther Lake products that use backside power. Samsung’s SF2P remains frontside‑power‑based and emphasizes channel mobility, strain, MOL/BEOL optimizations and DTCO rather than moving to backside contacts. The conference also showcased non‑logic developments including High‑NA EUV stitching, CFET work, post‑copper interconnect explorations, new SRAM scaling ideas, demonstrations toward 1000‑layer multi‑bonded NAND, and 3D/Z‑angle DRAM prototypes.

rss · Semianalysis · Dec 10, 02:40

**「GAA nanosheets and backside power delivery」** Gate-All-Around \(GAA\) nanosheet transistors are the near-term successor to FinFETs, using stacked, gate-wrapped channels to continue density and performance scaling; VLSI 2026 focused on incremental &quot;half-node&quot; advances built on GAA rather than new transistor families. Backside power delivery \(options include direct backside contacts or indirect PowerVia versus traditional frontside rails\) is a key implementation choice because it changes how power and signal routing are partitioned in the BEOL and thus affects layout, heat dissipation, and performance trade-offs among TSMC A16, Intel 18A‑P, and Samsung SF2P.

**「Immediate consequence for designers and fabs」** Because foundries are diverging on power‑delivery \(DBC on TSMC A16, PowerVia plus targeted backside contacts on Intel 18A‑P, and frontside on Samsung SF2P\), chip designers and system architects must plan for different PDKs, cell libraries, BEOL flows and thermal models; in practice this means coordinating early with your chosen foundry for updated design rules and library IP and validating thermal/power delivery in emulation since TSMC’s DBC requires oxide‑bonding and very thin silicon with different heat‑dissipation paths. 

**Tags**: `#semiconductors`, `#process nodes`, `#EUV`, `#memory`, `#foundries`

---

<a id="item-tech-news-9"></a>
### [OpenAI textGrain watermarking for GPT-5.4](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 8.0/10

OpenAI, with researchers from the University of Pennsylvania and Yale, published a paper describing textGrain, an entropy‑calibrated watermarking method for language‑model text. The paper reports about a 90% detection rate for unedited GPT‑5.4 outputs and shows detection falling to 47.26% after 20% random word deletion; the authors say textGrain outperforms SynthID‑Text and TextSeal in their evaluations. OpenAI additionally reports the method is being used for eligible ChatGPT and Codex outputs in the EU and that API customers can voluntarily enable watermarking on supported models. These results and the deployment claim come from OpenAI’s paper and announcement and are not independently verified here.

telegram · zaihuapd · Dec 10, 06:30

**「Background: statistical watermarking for LLM text」** Statistical text watermarking embeds subtle, detectable patterns into a model&\#x27;s token choices so a detector can distinguish generated text from human-written text. The textGrain report frames its method as an &quot;entropy‑calibrated&quot; watermark whose detector needs only the generated text and a secret key and does not require knowledge of the generation budget used.

**「Practical consequence」** Because detection drops substantially when outputs are edited, organizations and investigators should not rely solely on textGrain for provenance of edited or transformed text; they should test detection on the kinds of edits their workflows see and combine watermark signals with other provenance or cryptographic measures. API customers who want to use the watermark should note OpenAI’s stated opt‑in availability on supported models and verify how the feature is enabled for their region and use case.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alphaxiv.org/abs/2610.textgrain-entropy-calibrated-watermarking">textGrain : Entropy - Calibrated Watermarking for Language Model ...</a></li>

</ul>
</details>

**Tags**: `#watermarking`, `#language-models`, `#AI-detection`, `#OpenAI`

---

<a id="item-tech-news-10"></a>
### [Kimi K3.1 Pro vs Claude Mythos 5 on AISI cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) ⭐️ 7.0/10

A blog post published on the cited cyber‑security blog reports that Kimi K3.1 Pro performed comparably to Claude Mythos 5 when both were run on the site&\#x27;s newly created cyber ranges. The write‑up names the two specific model versions and says the Kimi instance was used &\#x27;as released&\#x27; via API without additional jailbreaking or weight modifications; however, the evaluation appears to be an internal, closed benchmark with limited publicly available methodology or raw data, so the claim is currently based on the host&\#x27;s reported results rather than independently verifiable measurements.

hackernews · giuliomagnifico · Dec 9, 18:24 · [Discussion](https://news.ycombinator.com/item?id=50826435)

**「Prerequisite concepts」** Cyber ranges are simulated network and system environments used to run red-team/blue-team exercises and to evaluate automated offensive and defensive tools against realistic tasks. The AISI blog describes Kimi K3.1 Pro as an &quot;open weight&quot; model and reports it matched Claude Mythos 5 on those ranges, a claim that hinges on the meaning of &quot;open weight&quot; \(the post implies the model&\#x27;s weights can be run outside a vendor-hosted API\) and on the institute&\#x27;s internal benchmarking setup.

**「What defenders and evaluators should do next」** Because the result is based on a closed, internal exercise, security teams and procurement groups should treat the claim as a prompt to request the blog&\#x27;s evaluation methodology and to run independent red‑team tests before changing defenses or supplier choices; defenders should also review API access controls and monitoring for any high‑capability models to reduce abuse risk while reproducible, published benchmarks are obtained.

**「Main community reactions」** Commenters expressed strong skepticism about LLM benchmark validity and highlighted security implications: some warned that high‑capability models could enable automated, large‑scale attacks, while others noted the importance of reproducible methods and questioned whether the post equates lack of refusals to an engineering or safety gap.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges">Kimi K 3 . 1 Pro performs comparably to Claude Mythos 5 on our ...</a></li>

</ul>
</details>

**Tags**: `#LLMs`, `#benchmarks`, `#cybersecurity`, `#model-comparison`

---

<a id="item-tech-news-11"></a>
### [Theta — weight-space VAE for neural network weights](https://weightspacelabs.ai/theta/) ⭐️ 7.0/10

Theta is a research prototype that trains a variational autoencoder directly on neural network weight tensors, with the goal of modeling and sampling functional networks from a learned latent space. The authors present the system as a &quot;foundation model&quot; for weights, but public evidence is limited: community discussion highlights that the technique has not been validated at large model scales and that the claims remain promising but unproven. The release has attracted significant interest as a novel weight-space approach to model generation, while important questions about scalability and empirical validation are outstanding.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**「Weight-space modeling explained」** Weight-space modeling trains a model to encode and decode other networks&\#x27; parameter tensors instead of text or images, so the learned latent represents a distribution over model weights.  That approach is implemented here as a weight-space variational autoencoder \(VAE\) which can compress, classify, and reconstruct models; Weight Space Labs&\#x27; Theta is a 3B-parameter VAE trained on 50,000 open-weight models curated from Hugging Face to learn that latent. 

**「Practical consequences」** Practitioners should not assume Theta can replace conventional training or be used in production without independent benchmarks: commenters noted the approach lacks testing on multi‑billion‑parameter models and the training‑set composition \(for example, how many entries are fine‑tunes of the same base model\) is unclear. Researchers and adopters who want to evaluate weight‑space generative methods should request code, model checkpoints, and clear dataset breakdowns, and run reproducible tests at the model scales they care about before considering integration.

**「Notable community reactions」** Several commenters argued that labeling a VAE over weights a &quot;foundation model&quot; is misleading, since foundation models are usually large pretrained models with broad downstream utility; others expressed skepticism that a VAE trained on smaller or mixed‑quality weight sets will scale to &gt;3B parameters. Community members also asked for transparency about the training corpus \(for example, whether many of the claimed models are fine‑tunes of the same base model\).

<details><summary>References</summary>
<ul>
<li><a href="https://weightspacelabs.ai/theta/">Theta : the first foundation model of neural networks, by Weight Space ...</a></li>
<li><a href="https://huggingface.co/weightspacelabs/theta-200M">weightspacelabs/ theta -200M · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#weight-space-modeling`, `#variational-autoencoder`, `#model-generation`, `#research-prototype`, `#community-discussion`

---

<a id="item-tech-news-12"></a>
### [Don&\#x27;t let the NSA pick internet cryptography](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 7.0/10

An opinion piece argues that new cryptographic standards for the internet should be chosen independently of the U.S. National Security Agency \(NSA\), urging standards bodies, vendors, and engineers to look beyond NSA-curated recommendations. The article is advocacy rather than a technical specification; the author&\#x27;s credentials are not supplied in the item metadata, and the call to action has generated active community debate about trust, past NSA actions, and practical implications for internet security.

hackernews · charlieok · Dec 9, 18:16 · [Discussion](https://news.ycombinator.com/item?id=50826306)

**「Standards, trust, and why independence matters」** Cryptographic standards are the published algorithm and parameter specifications \(for ciphers, key sizes, random-number generators, and related protocols\) that libraries, operating systems, and internet services implement; because these standards are widely adopted, a flaw or intentionally weakened choice can compromise large numbers of systems. The essay participates in an ongoing debate about who should set those standards and how to insulate the process from perceived or real intelligence‑agency influence, since such influence can reduce trust and slow or prevent adoption of new algorithms.

**「Impact」** A concrete near-term consequence is heightened pressure on standards organizations and implementers to justify reliance on NSA-recommended algorithms and to adopt more transparent review and selection processes; developers and vendors should be prepared to document why they trust particular algorithms and to consider alternatives endorsed by independent cryptographers.

**「Community discussion」** Commenters disagree about how much to distrust the NSA: some cite historical NSA interference in standards \(for example, debated changes to DES\) and argue for independent vetting, while others note that some NSA contributions \(such as nontransparent S-boxes that later proved robust\) complicate a simple distrust narrative; additional comments raised Bitcoin&\#x27;s secp256k1 as a &\#x27;canary&\#x27; for algorithm safety and questioned the author&\#x27;s technical independence.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dual_%282022_film%29">Dual (2022 film ) - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security`, `#privacy`, `#policy`, `#internet-infrastructure`

---

<a id="item-tech-news-13"></a>
### [Greg Kroah-Hartman: 2026 Linux security fixes +500%](http://social.kernel.org/) ⭐️ 7.0/10

Greg Kroah-Hartman, the Linux stable-kernel maintainer, said in slides for his Dec 9 talk &quot;Linux in the Land of LLMs&quot; that 2026 stable-kernel activity rose sharply versus 2025: about 40% more accepted changes, ~200% more bug fixes, and ~500% more security fixes. These figures come from his presentation slides and are his reported measurements; the claim lacks methodological detail in the available report and has not been independently corroborated. Kroah-Hartman framed the numbers as evidence of significantly increased maintainer pressure.

telegram · zaihuapd · Dec 9, 10:35

**「Why stable-kernel activity metrics matter」** The Linux &quot;stable&quot; kernels are maintained by Greg Kroah‑Hartman and focus on backporting important bug and security fixes to released kernel series; activity on that tree is a direct measure of maintenance and security workload for kernel maintainers and downstream distributors. In his OSS Japan keynote titled &quot;Linux in the Land of LLMs,&quot; Kroah‑Hartman showed slides reporting year‑over‑year increases in accepted changes \(~+40%\), bug fixes \(+200%\), and security fixes \(+500%\); the slides are the source of those figures but do not provide a detailed methodology or independent verification.

**「Immediate consequence for maintainers and downstreams」** If the reported increases are accurate, kernel maintainers, distribution and embedded-vendor backport teams, and CI/testing infrastructure should expect substantially higher volumes of patches and security triage work. Organizations that ship Linux kernels should plan for increased review and backporting effort, tighter CVE triage workflows, and possibly more automation or staffing to keep long-term-support branches up to date.

<details><summary>References</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Linux-500p-Security-Fixes">Linux Kernel Security Fixes Are Up 500 % For The Year - Phoronix</a></li>

</ul>
</details>

**Tags**: `#linux`, `#kernel`, `#security`, `#maintenance`, `#open-source`

---

<a id="item-tech-news-14"></a>
### [Apple appeals €1.84B EU antitrust fine](https://www.wsj.com/tech/apple-challenges-eus-2-billion-antitrust-fine-7fb20883?st=Yjzs9h&amp;amp;reflink=desktopwebshare_permalink) ⭐️ 7.0/10

Apple has filed an appeal against a €1.84 billion antitrust fine and its lawyers appeared before the EU&\#x27;s second-highest court on December 9. The penalty relates to how Apple treated music-streaming apps on the App Store; the European Commission opened its investigation in 2020 after a complaint. Apple told the court there is no credible evidence that music-streaming apps or users were harmed, and it is formally contesting the Commission&\#x27;s finding. The company’s statement and the court appearance are reported by the supplied source.

telegram · zaihuapd · Dec 9, 15:21

**「Why this appeal is possible」** EU competition rules let the European Commission open formal probes after a complaint and impose fines that companies can challenge before the EU’s second‑highest court. The Commission opened a formal investigation into Apple’s App Store terms in 2020 after a company complaint, and that probe produced the €1.84 billion fine Apple is now appealing.

**「Immediate consequence」** Because Apple has appealed and is litigating the decision before the EU court, the fine’s final outcome and any obligation to pay or change App Store rules will be delayed until the court issues a ruling; affected developers and music-streaming services should expect continued legal uncertainty and follow the case for rulings that could alter platform requirements or enforcement. Monitoring the court docket is a practical next step for stakeholders who may be affected by any eventual remedy.

**Tags**: `#antitrust`, `#apple`, `#app-store`, `#eu-regulation`

---

<a id="item-tech-news-15"></a>
### [OpenAI: ChatGPT uses 0.97 ml water per query \(data-center\)](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) ⭐️ 7.0/10

OpenAI published a report on December 9 that estimates ChatGPT and Codex used on average 0.97 milliliters of water per query inside data centers, plus about 11 milliliters per query attributable to U.S. power‑generation. The company also reports that inference‑side energy per query fell 27% and data‑center water use per query fell 49% between March and July 2026. Those figures cover only slightly more than a quarter of the service&\#x27;s inference compute and explicitly exclude training, API traffic, and chip manufacturing, so they are partial operational measurements rather than full lifecycle footprints.

telegram · zaihuapd · Dec 10, 01:50

**「Background」** Per‑query \(inference\) measurements capture the energy and water used to serve user requests, which is different from the separate, often larger impacts of training models and manufacturing hardware. OpenAI&\#x27;s report is based on real ChatGPT and Codex requests from July 2026 and compares metrics from March through July 2026 for operational changes.

**「Impact」** Because the reported numbers cover only ~25% of inference compute and omit training, API traffic, and chip production, they cannot be used alone to compare overall lifecycle environmental footprints across models or vendors; organizations and reporters should request full‑scope methodology and coverage before extrapolating these per‑query figures to total emissions or water use. The reported March–July reductions do indicate measurable operational efficiency gains on the covered infrastructure, which operators can use as evidence when evaluating short‑term efficiency improvements.

**Tags**: `#sustainability`, `#energy-efficiency`, `#data-centers`, `#OpenAI`

---

<a id="item-tech-news-16"></a>
### [App Store 2026: ChatGPT, Gemini Top Free iPhone Apps](https://appleinsider.com/articles/26/12/09/chatgpt-gemini-beat-social-media-in-2026s-free-iphone-app-rankings) ⭐️ 7.0/10

Apple published its 2026 iPhone app rankings, listing ChatGPT and Google Gemini as the top two free iPhone apps and providing separate top-10 lists for free and paid apps. The free top 10 also includes TikTok, WhatsApp, Google, Threads, YouTube, Instagram, Gmail, and CapCut; the paid top 10 includes Shadowrocket, HotSchedules, AnkiMobile Flashcards, and Procreate Pocket among others. Apple notes Gemini rose from 10th in 2025 to 2nd in 2026, Threads fell from 2nd to 6th, Claude appears at 13th, and three AI assistant apps are in the top 15; the full lists are available in the App Store&\#x27;s Today tab. 

telegram · zaihuapd · Dec 10, 03:00

**「Background」** Apple&\#x27;s year-end App Store charts are compiled and published in the App Store Today tab to show the year&\#x27;s most-downloaded free and paid iPhone apps, and are presented as Apple’s rankings rather than independent performance measurements.

**「Impact」** The prominence of AI assistants in the top ranks—two of the top three free apps and three assistants in the top 15—signals strong consumer demand for conversational AI on iPhone; developers and product teams should consider prioritizing assistant/AI features and App Store optimization if they want to compete for downloads, while social-media apps may need to adjust engagement or feature strategies in response.

**Tags**: `#app-store`, `#ai-assistants`, `#mobile-apps`, `#tech-industry`, `#rankings`

---

<a id="item-tech-news-17"></a>
### [Google AI Ultra opens Gemini 4 to third‑party coding agents \(pilot\)](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents) ⭐️ 7.0/10

Google DeepMind is running a 30‑day pilot that lets Google AI Ultra subscribers invoke Gemini models from selected third‑party coding agents, with those calls billed against a separate monthly usage pool. The pilot — intended to gather developer feedback — supports Gemini 4 Neon, Carbon, Hydrogen and Gemini 3.5 Flash‑Lite and includes Amp, Vercel’s fx, Hermes Agent, omp, OpenClaw, OpenCode and Pi. The trial runs through January 9, 2027, is limited to personal Gmail accounts, and excludes AI Pro, Plus, Workspace and enterprise customers; heavy coding workloads are still recommended to use Antigravity, which has the highest usage cap.

telegram · zaihuapd · Dec 10, 04:36

**「Background」** Quota pools determine how much model usage subscribers can consume each month; Google previously exposed Gemini models through channels such as Antigravity, Gemini apps and AI Studio. This pilot separates calls made from the listed third‑party coding agents into their own monthly pool so those calls do not reduce a user’s existing Antigravity/Gemini/AI Studio allotment.

**「Impact for developers」** Developers integrating coding assistants should check that end users are signed in with a personal Gmail \(enterprise/Workspace accounts are not eligible\), add fallbacks or messaging for ineligible accounts, and monitor the pilot’s separate third‑party usage pool because those calls will not draw from existing Antigravity/Gemini/AI Studio quotas; for heavy or high‑volume coding, continue to route users to Antigravity where available.

**Tags**: `#AI models`, `#developer tools`, `#third-party integrations`, `#quota management`

---

<a id="item-tech-news-18"></a>
### [OpenAI adds ChatGPT violence interventions](https://openai.com/index/violence-interventions-in-chatgpt) ⭐️ 7.0/10

OpenAI is rolling out a violence-intervention feature in ChatGPT that displays in‑chat warnings for persistent violent interest, can terminate individual conversations so users cannot reopen them, and can temporarily suspend accounts that repeatedly exhibit concerning violent behavior. OpenAI says the measure targets sustained, worrying interest in violence rather than ordinary discussion of violent news or events. In a pilot, OpenAI reported that accounts with these protections enabled sent 43% fewer messages flagged as potentially harmful. The announcement does not include technical rollout details or precise enforcement thresholds.

telegram · zaihuapd · Dec 10, 05:13

**「Prior ChatGPT safety work」** ChatGPT is a dialogue‑oriented assistant whose conversational format \(follow‑ups, turns, and thread context\) makes it possible to apply safety controls at the message and conversation level. OpenAI has already described a partnership with Moonshot to introduce earlier, in‑chat interventions aimed at preventing violence‑related harm, which is the direct precursor to the warnings, conversation endings, and temporary account pauses now being rolled out.

**「Impact」** End users may experience abrupt conversation closures and temporary account suspensions when behavior is judged persistently concerning; platform operators and integrators should prepare to handle closed conversations and account‑suspension states and to update support, logging, and appeal workflows because users reportedly cannot reopen ended conversations.

<details><summary>References</summary>
<ul>
<li>OpenAI and Moonshot partner to introduce earlier interventions to help prevent violence-related harm | OpenAI</li>
<li>Introducing ChatGPT | OpenAI</li>

</ul>
</details>

**Tags**: `#AI safety`, `#content-moderation`, `#ChatGPT`, `#product-update`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed raises federal funds target to 4.00–4.25%](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm?v=2) ⭐️ 9.0/10

The Federal Reserve on Dec. 9, 2026 unanimously raised the federal funds target range by 25 basis points to 4.00–4.25% \(actual\). Fed projections released with the decision show officials expect at least 50 additional basis points of tightening in 2027 \(projection\).

telegram · zaihuapd · Dec 10, 00:21

**「background」** The Federal Open Market Committee, which sets the federal funds target range \(the Fed&\#x27;s main short-term interest-rate tool\), voted 12–0 on Dec. 9, 2026 to raise the range by 25 basis points to 4.00–4.25%.

**「impact」** Higher policy rates will raise short-term borrowing costs for households and businesses, which the Fed says should help bring inflation back toward its 2% target.

<details><summary>References</summary>
<ul>
<li>Fed Raises Rates by 25 BPS, Signals Further Tightening in 2027 | KuCoin</li>

</ul>
</details>

**Tags**: `#monetary policy`, `#interest rates`, `#Federal Reserve`, `#inflation`, `#macro`

---

<a id="item-finance-news-2"></a>
### [Top CEOs to join White House AI security roundtable](https://www.cnbc.com/2026/12/09/white-house-ai-security-meeting.html) ⭐️ 8.0/10

The White House will convene a roundtable on artificial intelligence and critical‑infrastructure security attended by JPMorgan CEO Jamie Dimon, Goldman Sachs CEO David Solomon and other major executives, according to a U.S. administration official; no concrete policies or binding rules were announced.

rss · CNBC Finance · Dec 9, 14:35

**「background」** The meeting is convened by President Donald Trump&\#x27;s Super Intelligence Task Force, co‑chaired by Director of National Intelligence Jay Clayton and Office of Personnel Management Director Scott Kupor, and aims to deepen coordination between the government and private operators of banking, utilities, logistics and other critical infrastructure.

**「impact」** Analysts told CNBC the roundtable is likely to accelerate threat‑sharing and push banks, utilities, logistics firms and tech companies to fast‑track encryption and post‑quantum cryptography upgrades.

**Tags**: `#AI security`, `#critical infrastructure`, `#cybersecurity`, `#policy`, `#finance`

---

<a id="item-finance-news-3"></a>
### [Bloomberg: Contract NAND Prices Fall, AI-driven Memory &\#x27;Supercycle&\#x27; Shows Cracks](https://www.bloomberg.com/news/articles/2026-12-08/cracks-emerge-in-memory-supercycle-after-threats-to-ai-demand) ⭐️ 8.0/10

Bloomberg reports November contract prices for smartphone NAND flash \(the common storage chips used in phones\) fell for the first time in nearly two years while server-memory prices stabilised; Samsung, SK Hynix and Micron lost about $960 billion in combined market value since October \(Bloomberg\). Bernstein analysts forecast memory prices may peak within a year and that NAND prices could begin falling within six months \(Bernstein, via Bloomberg\).

telegram · zaihuapd · Dec 9, 13:37

**「Background」** Bloomberg reported that in November contract prices for smartphone NAND flash fell for the first time in nearly two years and server‑memory prices stabilized, and Bernstein analysts warned memory prices may peak within a year with NAND likely to start falling within six months.

**「impact」** This most directly affects investors in major memory-chip makers — the reported ~$960 billion market-cap decline shows valuation risk if AI-driven demand softens — and may pressure suppliers&\#x27; revenues and make further memory-focused hardware investment less attractive.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/memory-stocks-plunge-samsung-merely-meets-expectations-bernstein-sees-dram-nand-prices">Micron , SanDisk Plunge As Bernstein Calls The Memory ... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#memory-chips`, `#AI-demand`, `#markets`

---

<a id="item-finance-news-4"></a>
### [NVIDIA files delayed 10‑Q; CEO Huang’s base pay cut to $1](https://www.reuters.com/technology/nvidia-ceo-huangs-salary-cut-1-year-2026-12-09/) ⭐️ 8.0/10

NVIDIA filed a delayed Form 10‑Q disclosing material weaknesses in its financial‑reporting internal controls \(without reporting prior accounting misstatements\). The board cut CEO Jensen Huang’s annual base salary from $1.5 million to $1 through fiscal 2028 and removed additional cash and equity awards, Reuters reports.

telegram · zaihuapd · Dec 10, 01:05

**「background」** NVIDIA filed its previously delayed Form 10‑Q after an internal review identified “material weaknesses” in its internal control over financial reporting \(a risk of accounting errors\), and the board’s compensation committee cut CEO Jensen Huang’s base salary from $1.5 million to $1 through fiscal 2028 following his brief November resignation and reinstatement.

**「impact」** NVIDIA investors face increased uncertainty about the reliability of the company&\#x27;s financial reporting because the disclosure of material internal‑control weaknesses may affect confidence in future filings; the pay cut signals heightened board scrutiny of executive compensation and governance.

<details><summary>References</summary>
<ul>
<li><a href="https://www.axios.com/2026/12/09/nvidia-10q-earnings-filing-delayed">Nvidia just filed its delayed quarterly financial report</a></li>

</ul>
</details>

**Tags**: `#nvidia`, `#SEC-filing`, `#corporate-governance`, `#executive-compensation`, `#earnings-report`

---

<a id="item-finance-news-5"></a>
### [Gundlach warns of widening bank-loan spreads after Fed hike](https://www.cnbc.com/2026/12/09/gundlach-credit-deterioration-fed-rate-hike.html) ⭐️ 7.0/10

After the Federal Reserve raised its benchmark interest rate by 0.25 percentage point \(actual\) and signaled two further hikes next year \(Fed forecast\), DoubleLine CEO Jeffrey Gundlach said bank-loan spreads are &quot;well over 1,000 basis points&quot; and warned this could cause refinancing strains.

rss · CNBC Finance · Dec 9, 22:31

**「Background」** The quarter-point increase was the Fed&\#x27;s second rate hike in 2026 and policymakers&\#x27; projections showed two additional rate increases expected next year.

**「Impact」** Gundlach said widely widened bank-loan spreads and many loans maturing in the next two years could make refinancing difficult for borrowers and raise credit stress for investors in leveraged bank loans; he recommended hedges including about 9% in gold and exposure to an equal-weight S&amp;P 500 ETF.

**Tags**: `#Federal Reserve`, `#credit risk`, `#interest rates`, `#portfolio strategy`

---

<a id="item-finance-news-6"></a>
### [HKEX to cancel Evergrande Auto listing from 14 Dec 2026](https://www.stcn.com/article/detail/4373875.html) ⭐️ 7.0/10

Hong Kong Exchanges announced it will cancel the listing status of China Evergrande New Energy Vehicle Group effective 14 December 2026 at 09:00 under Listing Rule 6.01A\(1\) after the company failed to meet the resumption guidance by the 30 September 2026 deadline, the exchange said.

telegram · zaihuapd · Dec 9, 10:51

**「Background」** Hong Kong Exchanges and Clearing \(HKEX\) said it will cancel the listing status of China Evergrande New Energy Vehicle Group effective 9:00 a.m. on 14 December 2026 under Listing Rule 6.01A\(1\) after the company failed to meet all resumption guidance by the 30 September 2026 deadline.

**「Impact」** The delisting directly affects the company&\#x27;s shareholders and other creditors by removing its Hong Kong market listing, which typically restricts share liquidity and may complicate trading and recovery of claims.

<details><summary>References</summary>
<ul>
<li><a href="https://doc.irasia.com/listco/hk/evergrandevehicle/announcement/ca200918.pdf">55008-02 A 1 .. 1</a></li>

</ul>
</details>

**Tags**: `#delisting`, `#Hong Kong`, `#regulatory action`, `#companies`, `#Evergrande`

---