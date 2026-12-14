<div align="center">
<img src="assets/profile-cover.svg" width="100%" alt="Azizcan Daştan — Vulnerability Researcher at Greenbone" />

[Greenbone](https://www.greenbone.net/en/) · [Research blog](https://mileniumsec.com) · [Repositories](https://github.com/azqzazq1?tab=repositories)
</div>

## Hey, I'm Azizcan.

I'm a **Vulnerability Researcher at [Greenbone](https://www.greenbone.net/en/)** with an interest in operating system internals, reverse engineering and vulnerability discovery.

I like understanding software at the point where its security assumptions stop making sense. My research spans Linux and Windows privilege boundaries, kernel security, root cause analysis and reliable vulnerability detection.

> I read source code for fun. Occasionally, the source code reads like a joke.

| Research interests | Technical focus |
| :--- | :--- |
| Vulnerability discovery & validation | Linux / Windows internals |
| Reverse engineering & root cause analysis | Kernel security & eBPF |
| Coordinated disclosure | Cloud & container security |

## Selected vulnerability research

| Case file | Research | Status |
|:--|:--|:--|
| **CVE-2026-7867** | Linux authorization and privilege boundaries | Coordinated disclosure; technical details withheld |
| **CVE-2025-14500** | IceWarp root cause analysis and reverse engineering | [Read analysis](https://mileniumsec.com/blog/icewarp-cve-2025-14500-root-cause-reverse-engineering) |



## Kernel & runtime security

<table><tr><td width="50%" valign="top">

### eBPF Telemetry Redaction

Research into the integrity of runtime security observations and the distinction between observed events and actual system behavior.

[▶ Research demo](https://www.youtube.com/watch?v=5CiSSglRJeo&t=4s)

</td><td width="50%" valign="top">

### LID

Linux Integrity Drift: research into AppArmor trust boundaries and the integrity of security decision inputs.

[↗ Research repository](https://github.com/azqzazq1/LID)

</td></tr><tr><td valign="top">

### SunnyMapBPF

Research into runtime state integrity in eBPF-based security monitoring systems, including Falco, Tracee and Tetragon.

[↗ Research repository](https://github.com/azqzazq1/SunnyMapBPF)

[![DOI](https://zenodo.org/badge/1251274742.svg)](https://doi.org/10.5281/zenodo.20413161)

</td><td valign="top">

### Research perspective

**Implicit trust.**

*The monitor says everything is fine. The researcher asks for evidence.*

</td></tr></table>

## Projects & experiments

| Project | Description |
|:--|:--|
| [**MCP36 PoC**](https://github.com/azqzazq1/mcp36-poc) | Public proof-of-concept research and attack surface validation |
| [**Judozi**](https://github.com/azqzazq1/judozi) | Linux kernel security and privilege escalation research framework |
| [**LXPEN**](https://github.com/azqzazq1/lxpen) | Hierarchical Probabilistic Decomposition (HPD), experimental password research |

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20366383.svg)](https://doi.org/10.5281/zenodo.20366383) · [HPD documentation](https://github.com/azqzazq1/lxpen/blob/main/docs/HPD-ALGORITHM.md)

### LXPEN benchmark

<img src="assets/research-benchmark.svg" width="100%" alt="LXPEN and Hashcat experimental comparison" />

| CPU-only experiment | LXPEN v0.4 | Hashcat v6.2.6 |
|:--|--:|--:|
| Recovered | 18/20 | 13/20 |
| Runtime | 0.56 s | 3.95 s |
| RAM | 4.4 MB | 475 MB |

<sub>Self-reported results from the original 20-hash experiment; not a general performance claim.</sub>


## How I approach research

```mermaid
flowchart LR
 A[Read the source] --> B[Question assumptions]
 B --> C[Reproduce]
 C --> D{Evidence?}
 D -->|Not enough| A
 D -->|Yes| E[Document and validate]
```

## Languages & tools

**C · C++ · Python · Go · Crystal · Bash**

Linux · Windows · eBPF · Docker · Kubernetes · AWS

## GitHub activity

<div align="center">
<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=azqzazq1&theme=github_dark" alt="GitHub statistics" />
<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=azqzazq1&theme=github_dark" alt="Repository languages" />
<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=azqzazq1&theme=github_dark" alt="Commit languages" />
<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=azqzazq1&theme=github_dark&utcOffset=3" alt="Activity by hour" />
<img width="97%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=azqzazq1&theme=github_dark" alt="Contribution timeline" />

*Commit counts are not a performance metric.*
</div>


---

<div align="center">

**It works. But should it?**

[GitHub](https://github.com/azqzazq1) · [Blog](https://mileniumsec.com)

<sub>Personal research and opinions are my own, not official statements by my employer.</sub>
</div>
