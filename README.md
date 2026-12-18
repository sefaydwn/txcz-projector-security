# TXCZ Projector Security Research

**Status:** Preliminary, evidence-led investigation  
**Last updated:** 2026-12-18  
**Scope:** One RK3326-based TXCZ Android 12 projector examined by its owner.

This project documents a read-only security investigation into a TXCZ projector firmware image and its preinstalled software. It is intended to help other owners identify comparable indicators without assuming that every TXCZ device is infected.

## Current assessment

- A file at `/system/bin/daemon12138` on the examined device was reported to have the same SHA-256 as a previously collected ARM Android sample associated with the GreedyRat malware family in external threat-intelligence material.
- The init configuration contains a service entry for that binary. The observed init logs repeatedly show execution failing with `Permission denied` and exit status 127 because the file had mode `0000`.
- These observations establish a strong artifact match and attempted service launches. They do **not** establish that this daemon successfully executed, that it maintained a command-and-control connection, or that every TXCZ projector is affected.
- The TXBOX application contains code-level indicators for device registration, task models, APK install/uninstall event handling, shell utilities, log collection, and TLS trust-all helper classes. Presence of these classes does not prove that each capability is used or that the app is malicious.

## Contents

- [Evidence and confidence levels](docs/findings.md)
- [Read-only reproduction guide](docs/reproduction.md)
- [Safety and disclosure guidance](docs/safety.md)

## Handling policy

No device serial numbers, MAC addresses, local IP addresses, account data, private logs, APKs, or executable malware samples are published here. Hashes and sanitized technical observations are preferred. Do not execute the suspicious binary or change its permissions as part of verification.

## Contributions

Reports from other owners are welcome if they include device/board identifiers, firmware properties, exact commands, timestamps, and sanitized outputs. Clearly distinguish direct observations from assumptions. Do not upload personal data or proprietary firmware without permission.
