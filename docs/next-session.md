# Next-session handoff

**Resume point:** 2026-12-18  
**Device:** RK3326 / Android 12 / TXCZ firmware family  
**Repository:** `sefaydwn/txcz-projector-security`

## Immediate status

1. Device contains `/system/bin/daemon12138`; reported SHA-256 exactly matches the collected sample hash `af1ecf...`.
2. The file was initially observed as `0755`; the owner later deliberately applied `chmod 0000` as a mitigation. Subsequent init launch attempts failed with `Permission denied` and status 127.
3. Init service definition and vendor property triggers remain in firmware.
4. `persist.daemon12138_switch=0`; `persist.txcz.boot.enable=1`.
5. No successful daemon process or attributable active C2 session has been demonstrated.
6. `/data/adb/prebuilt` was reported empty; Magisk `service.d` and `post-fs-data.d` directories were absent.
7. TXBOX 546 is installed as an updated APK over system version 537. Static indicators require call-path analysis.
8. TXCZ OTA package exists but was observed stopped; its privileged permissions alone do not establish abuse.

## The exact unfinished task

The first broad DEX string scan against TXBOX 546 has now been run. It returned additional indicators including `doTask`, `apkInstall`, `downThenInstall`, `allowInstallApk`, `EXEC_CMD`, `boxSerial`, and the custom registration action. This is documented in `docs/txbox-static-analysis.md`. These are still static strings, not proof of execution.

```sh
unzip -p /data/app/~~rpRLy4HZ9Ud-CIEyHcxIHw==/com.shzhtxcz.txbox-TdfMUunVbMT-4evNxHEAeg==/base.apk classes.dex | strings | grep -iE 'register|task|upload|install|uninstall|shell|exec|command|deviceId|serial|macAddress|imei|logCollect|heartbeat|videoadmin|api.shzhtxcz' | head -n 180
```

The broad scan output was received. The next pending action is a narrower read-only scan for URLs, registration identifiers, task dispatch, shell, and install markers; its output has not yet been received.

## Best next actions

1. Obtain the output of the narrower DEX scan for URLs, `boxSerial`, task dispatch, shell, and package-install markers. Redact device identifiers and tokens.
2. Then prioritize offline static decompilation of TXBOX 546: manifest, call sites of `RegisterService`, task parsing, `ShellUtils2`, ProcessBuilder/Runtime.exec, PackageInstaller, logging/upload code, and TLS configuration.
3. Compare signing certificates of TXBOX system version 537 and updated version 546.
4. Preserve a sanitized timeline of all new results and update this repository immediately after each meaningful finding.
5. Investigate init event semantics and restart behavior from exact init logs/config, without changing device state.
6. If a clean firmware is considered, first identify the exact board revision, RAM/eMMC, display controller, Wi-Fi chipset, boot/recovery method, and a verified firmware image. Do not flash generic HY300/RK3326 firmware.

## Operational safety

- Keep the projector disconnected from the primary home network or isolated while status is unresolved.
- Do not enter personal credentials on it.
- Do not execute the daemon, chmod it, delete it, or edit init files as a test.
- Do not disable or remove OTA/TXBOX components until their dependencies and recovery path are understood.
- Do not change SELinux to Enforcing without validating vendor policy.
- Do not upload proprietary APKs, full firmware, private logs, serials, MACs, IPs, Wi-Fi credentials, or tokens to this public repository.

## Tooling / terminal note

The device's `su` implementation rejects `su -c` with `invalid uid/gid '-c'`. The working root form was `su 0 id`; once the prompt is `#`, run commands directly without another `su`. Multi-line paste sometimes broke in the terminal, so compact single-line commands were more reliable.


## Supplemental history received — Gemini transcript (18 Dec 2026)

A user-uploaded export of the prior Gemini session was reconciled into [docs/gemini-session-reconciliation.md](gemini-session-reconciliation.md). It confirms the mode-000 permission was deliberately applied after the file was initially observed as 0755; the binary was copied to `/data/local/tmp/daemon12138.bak` and later to `/sdcard/Download/daemon12138.bak`. It also records a pre-mitigation root process (PID 855) after standby, the 12 disabled packages, Projectivy as HOME, the open unauthenticated TCP ADB listener on 3268, earlier un-attributed listeners on 12101/10121, and unresolved external socket endpoints.

**Do not infer:** the earlier socket endpoints are not attributed to the daemon; UDP/53 alongside Private DNS is not, by itself, proof of DNS leakage; OEM AdService strings are not by themselves proof of botnet activity. The personal Google account's removal from the projector is not confirmed in the transcript.

**Current safe continuation:** preserve the owner-applied mode `0000` and backups untouched; do not describe `0000` as the firmware default. Use root only for read-only checks. Verify whether the backup file still exists and hash it; inspect current daemon/init state; attribute any remaining listeners to PIDs; preserve Bugjaeger while the owner is actively investigating. Do not close TCP 3268 without the owner's instruction.


## Supplemental evidence received — 2026-12-19

A sanitized review of the latest Bugjaeger logcat export is in [docs/logcat-analysis-2026-12-19.md](logcat-analysis-2026-12-19.md).

New evidence: 160 init launch attempts for `daemon12138` from 04:46:16 to 04:59:32, each blocked by `Permission denied` and status 127; two successful DNS-over-TLS queries; an `adbd` log stating `authentication not required`; two scrcpy server processes consistent with Bugjaeger diagnostics; and audit loss reaching `audit_lost=9735` with `rate limit exceeded`.

Do not interpret the failed init PIDs as successful daemon processes. The ADB message alone does not prove internet exposure. The logcat export is not a packet capture and contains insufficient data to exclude intermittent or encrypted traffic. The raw archive was not committed because it includes device/network identifiers.

Next step: correlate current daemon metadata/init state, process list and TCP listeners using read-only commands while preserving the active Bugjaeger connection. Do not modify the daemon, init files, ADB configuration or backups.


## Owner observation — remote power-off / red LED state (2026-12-19)

The owner reports that pressing the remote power button twice makes the projected image/light turn off and the device indicator becomes red, which had previously been interpreted as the projector being fully powered off. However, while the indicator is red and there is no projected image, the owner can still interact with the Android device through the connected diagnostic/control setup and use it normally.

**Working interpretation (not yet verified):** the remote command may place the projector into a display/light-source-off or standby state while the Android SoC remains powered and operational. Do not call this a full shutdown until verified. This may explain why a daemon process (PID 855) was observed after standby in the earlier pre-mitigation session; it does not, by itself, prove malware persistence or autonomous restart.

**Read-only verification plan:** compare Android uptime, boot ID, kernel boot timestamp, process continuity, and init service state immediately before and after the remote power action. Record the LED state and whether the projection engine is off. If uptime and boot ID remain unchanged, that supports a standby/display-off transition rather than a full reboot. Do not change daemon permissions, init configuration, or power-management properties during this test.
