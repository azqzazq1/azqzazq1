<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:17251D,50:347B46,100:17251D&height=180&text=THE%20VULNERABILITY%20RESEARCHER&fontSize=36&fontColor=FFE45E&desc=AZQZAZQ1%20%E2%80%A2%20ISSUE%20%2301%20%E2%80%A2%20THE%20GREENBONE%20ERA&descSize=15&descAlignY=75" alt="The Vulnerability Researcher" />

<img src="https://readme-typing-svg.demolab.com?font=Permanent+Marker&size=25&pause=1800&color=E5B93C&center=true&vCenter=true&width=750&lines=Every+bug+has+an+origin+story.;The+patch+is+not+the+end.;Trust+boundaries+are+plot+twists." alt="Every bug has an origin story" />

![Issue](https://img.shields.io/badge/ISSUE-01-FFD447?style=for-the-badge&labelColor=202020)
[![Greenbone](https://img.shields.io/badge/VULNERABILITY_RESEARCHER-GREENBONE-4B963B?style=for-the-badge&labelColor=202020)](https://www.greenbone.net/en/)
![Status](https://img.shields.io/badge/STATUS-IN_RESEARCH-E34B40?style=for-the-badge&labelColor=202020)

**AZIZCAN DAŞTAN · THE HUMAN BEHIND THE HANDLE**

*No cape. Just source code, coffee and questionable amounts of curiosity.*

</div>

---

## 💥 ISSUE #01 — The Greenbone era

<table><tr><td width="65%">

### A new chapter begins.

I'm a **Vulnerability Researcher at Greenbone**, working in the world of vulnerability detection and security research. My personal research explores Linux internals, privilege boundaries, reverse engineering and the assumptions that make software vulnerable.

I care about understanding why a vulnerability exists, how to validate it and how to turn that understanding into reliable detection.

</td><td width="35%" align="center">

### 💬 Meanwhile, in the lab...

*“It works on my machine.”*

**But is it vulnerable on yours?**

[Greenbone ↗](https://www.greenbone.net/en/)

</td></tr></table>

## ⚡ ISSUE #02 — The CVE files

| Case file | Research | Status |
|:--|:--|:--|
| **CVE-2026-7867** | Linux authorization and privilege boundaries | Coordinated disclosure; technical details withheld |
| **CVE-2025-14500** | IceWarp root cause analysis and reverse engineering | [Read analysis](https://mileniumsec.com/blog/icewarp-cve-2025-14500-root-cause-reverse-engineering) |

> **PLOT TWIST!** The crash was only the beginning.

## 🧪 ISSUE #03 — Tales from the kernel

<table><tr><td width="50%" valign="top">

### 01 / eBPF Telemetry Redaction

Research into the integrity of runtime security observations and the distinction between observed events and actual system behavior.

[▶ Research demo](https://www.youtube.com/watch?v=5CiSSglRJeo&t=4s)

</td><td width="50%" valign="top">

### 02 / LID

Linux Integrity Drift: research into AppArmor trust boundaries and the integrity of security decision inputs.

[↗ Research repository](https://github.com/azqzazq1/LID)

</td></tr><tr><td valign="top">

### 03 / SunnyMapBPF

Research into runtime state integrity in eBPF-based security monitoring systems, including Falco, Tracee and Tetragon.

[↗ Research repository](https://github.com/azqzazq1/SunnyMapBPF)

[![DOI](https://zenodo.org/badge/1251274742.svg)](https://doi.org/10.5281/zenodo.20413161)

</td><td valign="top">

### 04 / The recurring villain

**Implicit trust.**

*The monitor says everything is fine. The researcher asks for evidence.*

</td></tr></table>

## 🔧 ISSUE #04 — Gadgets & experiments

| Project | Description |
|:--|:--|
| [**MCP36 PoC**](https://github.com/azqzazq1/mcp36-poc) | Public proof-of-concept research and attack surface validation |
| [**Judozi**](https://github.com/azqzazq1/judozi) | Linux kernel security and privilege escalation research framework |
| [**LXPEN**](https://github.com/azqzazq1/lxpen) | Hierarchical Probabilistic Decomposition (HPD), experimental password research |

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20366383.svg)](https://doi.org/10.5281/zenodo.20366383) · [HPD documentation](https://github.com/azqzazq1/lxpen/blob/main/docs/HPD-ALGORITHM.md)

### BAM! — LXPEN experimental benchmark

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFE45E','primaryTextColor':'#202020','primaryBorderColor':'#202020','fontFamily':'monospace'}}}%%
pie showData
    title LXPEN — recovered hashes (20 samples)
    "Recovered" : 18
    "Not recovered" : 2
```

| CPU-only experiment | LXPEN v0.4 | Hashcat v6.2.6 |
|:--|--:|--:|
| Recovered | 18/20 | 13/20 |
| Runtime | 0.56 s | 3.95 s |
| RAM | 4.4 MB | 475 MB |

<sub>Self-reported results from the original 20-hash experiment; not a general performance claim.</sub>

## 🔍 ISSUE #05 — Anatomy of a research day

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFE45E','primaryTextColor':'#202020','primaryBorderColor':'#202020','lineColor':'#699B56','secondaryColor':'#C5E6AF','tertiaryColor':'#F7B7A8','fontFamily':'monospace'}}}%%
flowchart TD
 A["ACT I: Read the source"] --> B["ACT II: Question the assumptions"]
 B --> C["ACT III: Reproduce & validate"]
 C --> D{"Evidence sufficient?"}
 D -->|Nope| A
 D -->|Yes| E["ACT IV: Document & disclose"]
 E --> F["FINALE: Reliable detection"]
```

**SFX:** *CLICK! CLACK! SEGFAULT!* — a perfectly ordinary afternoon.

## 🛠️ ISSUE #06 — The utility belt

<div align="center">

![C](https://img.shields.io/badge/C-FFE45E?style=for-the-badge&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-FFE45E?style=for-the-badge&logo=cplusplus&logoColor=black)
![Python](https://img.shields.io/badge/Python-FFE45E?style=for-the-badge&logo=python&logoColor=black)
![Go](https://img.shields.io/badge/Go-FFE45E?style=for-the-badge&logo=go&logoColor=black)
![Crystal](https://img.shields.io/badge/Crystal-FFE45E?style=for-the-badge&logo=crystal&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-FFE45E?style=for-the-badge&logo=gnubash&logoColor=black)

**Linux internals · Windows security · Cloud · Containers · Reverse engineering**

</div>

## 📊 ISSUE #07 — The activity panels

<div align="center">
<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=azqzazq1&theme=github_dark" alt="GitHub statistics" />
<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=azqzazq1&theme=github_dark" alt="Repository languages" />
<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=azqzazq1&theme=github_dark" alt="Commit languages" />
<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=azqzazq1&theme=github_dark&utcOffset=3" alt="Activity by hour" />
<img width="97%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=azqzazq1&theme=github_dark" alt="Contribution timeline" />

*Commit counts are not a superpower.*
</div>

---

<div align="center">

### TO BE CONTINUED...

**Every system has a story. Every vulnerability has a root cause.**

[GitHub](https://github.com/azqzazq1) · [Research blog](https://mileniumsec.com) · [Greenbone](https://www.greenbone.net/en/)

<sub>Personal research and opinions are my own; not official statements by my employer.</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:17251D,50:347B46,100:17251D&height=90&section=footer&text=NEXT%20ISSUE%3A%20THE%20BUG%20STRIKES%20BACK&fontSize=24&fontColor=FFE45E" alt="Next issue: The bug strikes back" />
</div>
