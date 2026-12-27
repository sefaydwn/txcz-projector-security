# HY300 Pro projector malware — solution and risk notice

**Case date:** 2026-12-27  
**Device examined:** One unbranded / HY300 Pro-class projector, Rockchip RK3326, Android 12, TXCZ firmware.  
**Device identifiers observed:** `rk3326_sgo`, `rk3326-V12_PaoTong-daemon12138`.

## Solution applied on the examined device

The work below records the state and actions reported by the owner. It is a case-specific containment result, not a universal repair guide.

1. **The suspicious daemon was prevented from executing.** The owner had previously changed `/system/bin/daemon12138` to mode `0000`. The file was retained as evidence; it was not deleted.
2. **The daemon service was stopped.** The owner set `persist.daemon12138_switch=0` and ran the Android init service stop operation. The subsequent output showed `init.svc.daemon12138=stopped`, the switch property at `0`, and no matching daemon process in `ps`.
3. **The owner reports multiple subsequent device restarts.** According to the owner, the daemon has not been able to run after those restarts. The mode-`0000` execution block remains a key part of this outcome.
4. **The TXCZ user package was already disabled for Android user 0.** This was observed in package-manager output; this document does not claim that disabling it alone stops every vendor component.
5. **The Android TV settings service was preserved.** The package `com.android.tv.settings` and its active `TaitouService` were not stopped, disabled, uninstalled, or modified. The package `com.shzhtxcz.txbox` was already disabled in an earlier device state; this final safe-stop work did not newly disable it. The exact mapping between that package and the projector's separate vendor settings screen was not conclusively established, so this report does not claim that the two settings interfaces have been fully reverse-mapped.

### Verified state versus limits

| Item | Case result |
|---|---|
| `/system/bin/daemon12138` | Still present; retained as evidence |
| Daemon file mode | `0000`, owner-applied execution block |
| `persist.daemon12138_switch` | `0` in the captured checks |
| Init service after stop | `stopped` in the captured check |
| Daemon process | No matching process in the captured post-stop process list |
| Reboot behavior | Owner reports several reboots without daemon execution |
| Init service definitions | Still present; not edited |
| TXCZ user package `com.shzhtxcz.txbox` | Already disabled for user 0 in captured package state |
| Android TV settings / `TaitouService` | Intentionally left running and untouched |
| Complete firmware eradication | **Not established** |

**Correct status wording: contained on the examined device; not proven eradicated from firmware.** The daemon binary and init definitions remain. A later firmware update, permission change, or other vendor mechanism could alter the state. The owner-reported reboot tests are useful operational evidence, but they do not prove that every persistence path has been removed.

## Actions this project does not recommend

The following operations were **not performed as part of the final safe-stop work** and are not recommended as general instructions for HY300 / HY300 Pro owners:

- Disabling, stopping, uninstalling, or clearing data for `com.android.tv.settings`, `TxczSetting.apk`, or `TaitouService`.
- Disabling or removing the projector's vendor settings app, launcher, remote-control, input, projection, casting, or update components without proving their dependencies.
- Deleting `/system/bin/daemon12138` or other files from `/system`, `/vendor`, `/product`, or `/odm`.
- Editing init service files, adding bind mounts, changing SELinux policy, or modifying boot scripts.
- Bulk-disabling packages based only on their installer attribution, name, permissions, or static strings.
- Running `pm clear` on vendor packages without accepting the loss of their settings and local data.
- Flashing firmware from another HY300/HY300 Pro listing, another board revision, or an unverified download.
- Treating a factory reset as proof that a system-partition component has been removed.

These actions can break the projector's settings screens, launcher, remote control, Wi-Fi, display output, boot process, or recovery path. Some can make the device unbootable. **This repository does not provide these as recommended cleanup steps.** Anyone who independently chooses to investigate them must identify the exact board and firmware, understand the consequences, preserve recovery options, and proceed at their own responsibility. For firmware-level repair, obtain a verified image and instructions from the supplier or a qualified repair provider for the exact board revision.

## Important distinction: two settings interfaces

This device exposes two different settings experiences:

- The projector's own TXCZ/vendor settings interface.
- Android TV / Android system settings, represented in this case by package `com.android.tv.settings`.

The APK at `/system/app/TxczSetting/TxczSetting.apk` belongs to package `com.android.tv.settings` and contains the runtime service name `com.shzhtxcz.txbox.service.TaitouService`. The service was observed active. Its exact role and dependency graph were not fully established. It was therefore deliberately left untouched. Do not infer that it is safe to disable from its TXCZ class name.

## What other owners should do

This case is not a universal HY300 malware diagnosis. HY300 is a retail label used across different hardware and firmware variants. First identify the actual SoC, board, Android build, and firmware family. A match to a model name, a MAC prefix, or a suspicious package name is not proof by itself.

For a potentially affected device, the conservative options are to keep it off sensitive networks while seeking model-specific guidance, preserve evidence, and ask the seller/manufacturer for a verified firmware and recovery route. Do not copy commands from another device without understanding the hardware and settings dependencies.

## Evidence and external research

- [Device findings and confidence levels](findings.md)
- [Live analysis and service state](live-analysis-2026-12-27.md)
- [No-flash containment record](live-cleanup-no-flash.md)
- [Cleanup and firmware recovery cautions](cleanup-and-recovery-plan.md)
- [QiAnXin XLab — GreedyRat technical research](https://blog.xlab.qianxin.com/greedyrat-turns-android-tv-boxes-into-a-money-making-cloud-phone-farm-proxyjacking-empire/)

XLab reported a TXCZ-firmware HY320 example in its GreedyRat research. That external report is relevant context, but it does not mean every HY300-labelled projector is affected or that every reported capability was active on this particular RK3326 unit.

---

This is an owner-led, single-device security case study. It is not an official vendor advisory, a certified malware-removal tool, or a guarantee of complete remediation.
