<div align="center">

<img src="assets/txcz-research-banner.svg" alt="TXCZ projector cybersecurity and digital forensics research banner" width="100%">

# HY300 Pro Projector Virus & Malware Investigation — TXCZ / RK3326 / daemon12138

### HY300 Pro virus check · Android projector malware research · GreedyRat / daemon12138 case study

<p>
  <img src="https://img.shields.io/badge/CASE-OPEN-0ea5e9?style=for-the-badge">
  <img src="https://img.shields.io/badge/PLATFORM-ANDROID%2012-3ddc84?style=for-the-badge&logo=android&logoColor=white">
  <img src="https://img.shields.io/badge/SOC-ROCKCHIP%20RK3326-2563eb?style=for-the-badge">
  <img src="https://img.shields.io/badge/METHOD-STATIC%20%2B%20LIVE%20EVIDENCE-7c3aed?style=for-the-badge">
</p>

[🛡️ Solution & risk notice](docs/solution-and-risk-notice-2026-12-27.md) · [📚 Casebook](docs/field-guide.md) · [🧾 Findings](docs/findings.md) · [🕒 Timeline](docs/research-timeline.md) · [🧭 Next steps](docs/next-session.md) · [📟 Logcat review](docs/logcat-analysis-2026-12-19.md) · [🧪 Live analysis — 2026-12-27](docs/live-analysis-2026-12-27.md) · [🛡️ Cleanup & recovery plan](docs/cleanup-and-recovery-plan.md) · [🧹 No-flash live cleanup](docs/live-cleanup-no-flash.md)

</div>

---

## 🧭 What is this project?

This is an independent **HY300 Pro projector virus and Android projector malware investigation** documenting one TXCZ-firmware Rockchip RK3326 projector running Android 12. The case began when the owner identified an unfamiliar privileged system binary named `daemon12138`, later associated by exact sample hash with the GreedyRat threat research context. The repository includes device-specific evidence, a practical containment outcome, and explicit warnings about risky cleanup steps. Search topics include HY300 Pro virus, HY300 projector malware, Android projector security, TXCZ firmware, RK3326 malware, daemon12138, and GreedyRat.

The goal is to understand what is on this device, what it can do, what actually happened, and what can safely be done next.

> **Scope matters:** this repository documents one examined device and its evidence. It does not claim that every TXCZ, HY-series, or RK3326 projector is infected.

## 🚨 Current case snapshot

| Area | Current assessment |
|---|---|
| Sample identity | The device binary's MD5 matches an indicator published in QiAnXin XLab's GreedyRat research. Its SHA-256 also matches a separately documented HY300 field sample. |
| Initial file permission | `0755` was the first observed mode in the earlier session. |
| Owner mitigation | The owner later deliberately applied `chmod 0000`. This is **not** the firmware's original permission. |
| Later init behavior | Attempts after the permission block failed with `Permission denied` / status 127. |
| Earlier runtime evidence | A root process (PID 855) was observed before the permission block, after standby. |
| Active C2 attribution | Not established from the captured network snapshots. |
| Current daemon state | Owner reports multiple reboots after the execution block; daemon has not been able to run. Last captured checks showed service `stopped` and no daemon process. |\n| TXCZ user package | `com.shzhtxcz.txbox` was already disabled for Android user 0 in captured package state. |\n| Settings safety | Projector settings and Android TV settings were preserved; active `TaitouService` was not stopped or modified. |\n| Overall status | Best-effort containment on the examined device; firmware-level eradication is not established. |

<details>
<summary>🧪 What the strongest sample match means</summary>

The exact MD5 match is strong evidence that the examined binary belongs to, or is identical to a sample associated with, the GreedyRat family in the cited threat-intelligence report. It does **not** prove that every reported GreedyRat capability was used on this projector, nor does it independently prove a live command-and-control session.

</details>

## 🗺️ Investigation map

```mermaid
flowchart TD
    A["📦 TXCZ RK3326 projector"] --> B["🔬 daemon12138 sample"]
    B --> C["🧬 Hash comparison"]
    C --> D["📚 External GreedyRat research"]
    B --> E["🧩 Go binary / strings / build metadata"]
    A --> F["⚙️ Init services and Android packages"]
    A --> G["🌐 Network listeners and sockets"]
    D --> H["🧾 Evidence assessment"]
    E --> H
    F --> H
    G --> H
    H --> I["🛡️ Safe remediation plan"]
```

## 🧰 What has been examined?

<table>
<tr><td width="52">🧬</td><td><b>Binary forensics</b><br>SHA-256 / MD5, ELF architecture, Go build metadata, pclntab, embedded strings and capability indicators.</td></tr>
<tr><td>⚙️</td><td><b>Android startup and persistence</b><br>Init service definitions, boot triggers, properties, process state and package/service inventory.</td></tr>
<tr><td>🌐</td><td><b>Network surface</b><br>ADB exposure, listening ports, DNS configuration and captured remote endpoints—with attribution limits clearly recorded.</td></tr>
<tr><td>🧩</td><td><b>OEM software</b><br>TXBOX package components, privileged permissions, services and disabled packages.</td></tr>
<tr><td>🧾</td><td><b>Independent comparison</b><br>Published GreedyRat indicators and another HY300 owner's technical field report.</td></tr>
</table>

## 📸 Casebook & research documents

| Document | What you will find |
|---|---|
| [📖 Illustrated field guide](docs/field-guide.md) | A guided overview of the case, key evidence and safe handling |
| [🧾 Findings & confidence](docs/findings.md) | Observations separated from interpretations and hypotheses |
| [🕒 Research timeline](docs/research-timeline.md) | Chronological record of commands, results and interventions |
| [🧑‍💻 Gemini session reconciliation](docs/gemini-session-reconciliation.md) | Earlier investigation history, package changes and permission timeline |
| [🧬 TXBOX static analysis](docs/txbox-static-analysis.md) | Package, manifest and code-indicator analysis |
| [🔍 Known indicators](docs/known-indicators.md) | Hashes, paths, domains and sample notes |
| [🧪 Read-only reproduction](docs/reproduction.md) | Inspection commands and evidence collection notes |
| [🛡️ Safety guidance](docs/safety.md) | Preservation, containment and remediation precautions |
| [📟 Logcat review — 2026-12-19](docs/logcat-analysis-2026-12-19.md) | 7,457-line Bugjaeger logcat review: daemon restart loop, DoT, ADB/scrcpy and audit limits |
| [🧪 Live analysis — 2026-12-27](docs/live-analysis-2026-12-27.md) | Latest daemon PID/service checks and factory-versus-updated TXCZ APK/DEX comparison |
| [🛡️ Cleanup & recovery plan](docs/cleanup-and-recovery-plan.md) | Safe containment, exact-firmware requirements, clean reinstall and post-flash verification checklist |
| [🧹 No-flash live cleanup](docs/live-cleanup-no-flash.md) | Device-specific containment record and read-only checks; risky optional actions are not recommendations |\n| [🛡️ Solution & risk notice](docs/solution-and-risk-notice-2026-12-27.md) | What was actually done, what remains, why both settings interfaces were preserved, and which risky actions this project does not recommend |
| [➡️ Next session handoff](docs/next-session.md) | The exact next tasks and unresolved questions |

## 🧷 Evidence rules

- **Observed** means present in a captured device output or preserved artifact.
- **Corroborated** means supported by an independent source or a second observation.
- **Inferred** means a technically plausible interpretation that still needs validation.
- **Unknown** means the available evidence cannot answer the question.

A string inside a binary is not proof that the related function ran. A network endpoint inside a sample is not proof that the device contacted it. A privileged permission is not, by itself, proof of malicious behavior.

## 🛑 Safety status

The suspicious binary is preserved as evidence and is **not to be executed**. The owner-applied mode `0000` is documented as a mitigation state. Backups, init definitions and system files should not be changed during evidence collection.

The projector should remain off sensitive networks while the investigation continues. Do not flash firmware until the exact board revision and a trustworthy matching image have been established.

## 🔎 Search terms and scope\n\nThis repository is intended to help owners researching phrases such as **HY300 Pro virus**, **HY300 projector malware**, **HY300 Pro malware removal**, **Android projector virus**, **TXCZ firmware security**, **RK3326 Android malware**, **daemon12138**, and **GreedyRat Android TV box malware**. These terms describe the subject of this single-device investigation; they are not a claim that every HY300 or HY300 Pro projector is infected. HY300 is used across multiple hardware variants, so always verify the actual SoC and firmware before applying another owner's findings.\n\n## 🤝 Research references

- [QiAnXin XLab — GreedyRat technical investigation](https://blog.xlab.qianxin.com/greedyrat-turns-android-tv-boxes-into-a-money-printing-cloud-phone-farm-proxyjacking-empire/)
- [Independent HY300 field report — MALWARE_FINDINGS.md](https://opencode.terrychan.org/BruBread/Hy300-Root/blob/main/MALWARE_FINDINGS.md)
- [The Hacker News — GreedyRat coverage](https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html)

---

<div align="center">

**🔐 Preserve evidence. Verify every claim. Change nothing blindly.**

<sub>Maintained as an owner-led device investigation · Last editorial refresh: 27 December 2026</sub>

</div>
