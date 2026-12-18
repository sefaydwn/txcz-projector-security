# TXCZ Projector Security Research

**Status:** Ongoing, evidence-led investigation  
**Last updated:** 2026-12-18  
**Scope:** One RK3326-based TXCZ Android 12 projector, examined by its owner.

This repository is the continuity record for the investigation. It separates direct device observations, static indicators, external threat-intelligence associations, hypotheses, and unresolved questions. It does not claim that every TXCZ/RK3326 projector is affected.

## Current assessment

- The on-device `/system/bin/daemon12138` SHA-256 was reported to match a separately collected ARM Android sample associated with the GreedyRat family in external threat-intelligence reporting.
- The binary was initially observed with mode `0755`. During prior mitigation, the owner deliberately changed it to `0000`; subsequent init attempts failed with `Permission denied` (status 127). The current mode is a mitigation state, not the firmware default.
- No successful execution or attributable active C2 connection has been established from the evidence collected so far.
- TXBOX version 546 contains static indicators for registration, task models, package install/uninstall handling, shell helpers, log collection, and TLS trust-all helpers. These indicators require code-path validation; they do not alone prove malicious behavior.
- The OTA package has privileged update-related permissions, but it was observed stopped. Such permissions may be expected for a system updater.

## Start here

0. [Illustrated casebook companion / field guide](docs/field-guide.md)
1. [Gemini session reconciliation and device action timeline](docs/gemini-session-reconciliation.md)

1. [Current handoff / next session](docs/next-session.md)
2. [Chronological research timeline](docs/research-timeline.md)
3. [Evidence and confidence levels](docs/findings.md)
4. [TXBOX static-analysis notes](docs/txbox-static-analysis.md)
5. [Known indicators and sample notes](docs/known-indicators.md)
6. [Read-only reproduction commands](docs/reproduction.md)
7. [Safety and disclosure guidance](docs/safety.md)

## Research discipline

Every new result should record: date/time, exact command, sanitized raw output, hash where relevant, interpretation, confidence, limitations, and next action. Never merge a hypothesis with an observed fact. Do not execute the suspicious binary, change its permissions, or delete evidence during verification.

## Privacy and artifact policy

Do not commit serial numbers, MAC addresses, local/public IPs belonging to the device, Wi-Fi names/passwords, account identifiers, private logs, tokens, proprietary APKs/firmware, or executable malware samples. Keep original artifacts privately and publish hashes plus sanitized observations only.
