# Live device analysis — 2026-12-27

## Scope and provenance

This entry records outputs supplied by the device owner during the 2026-12-27 live investigation. It supplements, and does not replace, the earlier evidence log. Commands shown below were read-only. No device files, permissions, init rules, or packages were modified during this session.

Device identity remains the previously documented RK3326 / Android 12 / `rk3326_sgo` TXCZ projector.

## 1. daemon12138 runtime and file state

Owner-provided observations:

- `getprop init.svc.daemon12138` returned `restarting` on repeated checks.
- `getprop persist.daemon12138_switch` returned `0`.
- `getprop init.svc_debug_pid.daemon12138` returned changing values: 4778, 4795, 4812, then 4830 in successive snapshots.
- For PID 4778, `ps -A | grep 4778` returned no process; `/proc/4778/cmdline`, `/proc/4778/status`, and `/proc/4778/attr/current` did not exist. `readlink /proc/4778/exe` returned no target.
- For PID 4812, `ls -ld /proc/4812` reported no such file and `/proc/4812/cmdline` was absent.
- PID 4795 was reported in a prior property snapshot but was not directly checked under `/proc`. PID 4830 was the latest property value in the final snapshot and was not yet checked under `/proc`.

The changing debug PID property plus missing earlier `/proc` entries is consistent with repeated short-lived start attempts, but the property alone is not proof of a live process. The latest PID (4830) still requires direct verification.

### Binary metadata

```
Path: /system/bin/daemon12138
Size: 10,763,632 bytes
Mode: 0000 (----------)
Owner: root
Group: shell
SELinux label: u:object_r:system_file:s0
Modify time: 2009-01-01 00:00:00
Change time: 2026-12-18 04:57:32.934037478 +0000
```

This mode prevents ordinary execution and is consistent with the earlier captured `cannot execv('/system/bin/daemon12138') ... Permission denied` / exit status 127 records. Earlier repository documentation records that the owner deliberately applied mode 0000 as a mitigation; it is not the firmware's original permission.

### Init configuration

`/system/etc/init/vendor.daemon12138.rc` contains:

```
service daemon12138 /system/bin/daemon12138
    user root
    group root
    seclabel u:r:su:s0

on property:sys.boot_completed=1
    start daemon12138
```

`/vendor/etc/init/hw/init.rk30board.rc` contains:

```
on property:persist.daemon12138_switch=1
    start daemon12138
on property:persist.daemon12138_switch=0
    stop daemon12138
```

These are two separate init event rules with potentially competing start/stop effects. Their presence alone does not establish which action wins at runtime. The property was observed as 0 while the service property reported restarting.

### Log evidence limitation

The 2026-12-27 logcat filter returned only boot-time records timestamped 01-01 00:00:05 for an SELinux property-read audit involving `persist.daemon12138_switch`, with `permissive=1`, and an unrelated init exec completion at 00:00:09.805. It did **not** return a fresh daemon-specific `cannot execv` message in that capture. The audit record's `permissive=1` applies to that denial record and does not prove global SELinux permissive mode.

## 2. TXCZ factory and updated APK comparison

Package paths observed:

- Factory APK: `/system/app/txczbox/txczbox.apk`
- Updated APK: `/data/app/~~rpRLy4HZ9Ud-CIEyHcxIHw==/com.shzhtxcz.txbox-TdfMUunVbMT-4evNxHEAeg==/base.apk`

### Whole-APK SHA-256

| APK | SHA-256 |
|---|---|
| Factory | `e1224e200c094e41139f929b57e06b335560cd850299dbccfad18ed30b6e7b38` |
| Updated | `ad86d6bea017950b8fbf361f83086f5b7265449053bf2482b4fb570ac4716574` |

### classes.dex SHA-256 and sizes

| APK | classes.dex size | SHA-256 |
|---|---:|---|
| Factory | 2,959,640 bytes | `09564d05751cf89c4675d28af0ddb02fe8abeb1e6a5e3a8691ada51d4aacec14` |
| Updated | 2,877,420 bytes | `3800aeb9f6615023f25100ee61440284899fcbabeeed9ed35af9f4dcbccec241` |

The DEX hashes and sizes differ, proving the compiled DEX payloads are not identical. This does not by itself identify the code changes or establish malicious behavior.

### Static string observations

The factory DEX string scan surfaced references including:

- `com.shzhtxcz.txbox.utils.RootCommandExecutor`
- `com.shzhtxcz.txbox.utils.ShellUtils2`
- `com.shzhtxcz.txbox.service.PreInstallIntentService`
- `com.shzhtxcz.txbox.receiver.DynamicInstallUninstallBroadcastReceiver`
- `InstallResultReceiver`, `UnInstallResultReceiver`, and `UploadModelApk`
- HTTP/HTTPS, OkHttp, Retrofit, and Android `PackageInstaller` API references.

The updated DEX scan surfaced:

- `ShellUtils2`
- `PreInstallIntentService`
- `DynamicInstallUninstallBroadcastReceiver`
- `InstallResultReceiver`, `UnInstallResultReceiver`, and `UploadModelApk`
- HTTP/HTTPS, OkHttp, Retrofit, and Android `PackageInstaller` API references.

`RootCommandExecutor` appeared in the displayed factory scan but not in the displayed updated scan. This is **not proof that the class was removed**: a string grep is incomplete, and names can change or be represented differently. The scans did not surface MQTT, Redroid, QEMU, or daemon12138 strings in the selected output; absence from this limited grep is not proof of absence from the APK.

These observations establish that TXCZ contains app-installation / uninstallation and shell-related code references, and that the two versions differ. They do not establish that the app used these mechanisms remotely or that it directly controls the native daemon.

## 3. Assessment — evidence versus hypotheses

### Observed

1. The device's `/system/bin/daemon12138` file is present, 10,763,632 bytes, mode 0000, owner root: shell, label `system_file`.
2. The init service definition and a separate vendor property-triggered start/stop rule both exist.
3. Service state repeatedly reported `restarting`; debug PID values changed. Earlier inspected PIDs 4778 and 4812 had no corresponding `/proc` entries.
4. The factory and updated TXCZ APKs and their `classes.dex` payloads have different SHA-256 values.
5. Both APK string scans surfaced install/uninstall receiver and pre-install service references; both surfaced shell utility and HTTP stack references. The factory scan additionally surfaced the `RootCommandExecutor` class descriptor.

### Supported interpretation

- The daemon is not demonstrated to be running in the inspected snapshots. Repeated init start attempts are plausible; the latest PID 4830 still needs a direct `/proc` check.
- Mode 0000 is a strong explanation for execution failures and is consistent with previously captured permission-denied records.
- TXCZ has code paths or dependencies associated with package installation and shell utilities, but static strings alone cannot establish their invocation, purpose, or remote control.
- APK DEX differences warrant a structured class/method comparison.

### Not established

- A live GreedyRat command-and-control session from this device.
- Current outbound traffic to any previously extracted infrastructure.
- Execution of cloud-phone / Redroid / QEMU functions on this projector.
- A direct control or delivery relationship between TXCZ and `daemon12138`.
- That the updated TXCZ APK is malicious, or that the factory APK is benign.
- The exact set of code changes between the two APK versions.

## 4. Next evidence collection

1. Check the latest PID 4830 immediately with `ps -A | grep 4830` and `ls -ld /proc/4830`; repeat only if the property changes.
2. Preserve complete current boot/log buffers around daemon start attempts; the last filtered capture did not include a fresh daemon exec failure.
3. Obtain both APKs for offline DEX disassembly and compare class/method inventories, manifest declarations, embedded endpoints, and call paths. Do not infer deletion from a missing `strings` match.
4. Trace whether TXCZ's install and shell code is called by an exported component, scheduled task, receiver, or privileged service before attributing behavior.
5. Keep the device and evidence unchanged; do not chmod, execute, delete, kill, patch init rules, or flash firmware during collection.

---
Entry created from owner-provided device outputs in the 2026-12-27 conversation. No binary payloads or APK files were uploaded by this entry.


## 5. Follow-up DEX string/class-descriptor comparison (2026-12-27)

The owner ran a focused strings scan over classes.dex in both APKs, filtering for shell, root-command, installation, registration, and logging class names. Results:

**Factory APK** /system/app/txczbox/txczbox.apk surfaced:
- com/blankj/utilcode/util/ShellUtils
- com/shzhtxcz/txbox/utils/ShellUtils2
- com/shzhtxcz/txbox/utils/RootCommandExecutor
- com/shzhtxcz/txbox/service/PreInstallIntentService
- com/shzhtxcz/txbox/receiver/DynamicInstallUninstallBroadcastReceiver
- com/shzhtxcz/txbox/receiver/InstallResultReceiver
- com/shzhtxcz/txbox/receiver/UnInstallResultReceiver
- com/shzhtxcz/txbox/service/RegisterService
- com/shzhtxcz/txbox/service/LogService
- com/shzhtxcz/txbox/model/UploadModelApk
- Related source-name strings including RootCommandExecutor.java, ShellUtils.java, ShellUtils2.java, PreInstallIntentService.kt, and receiver/service source names.

**Updated APK** /data/app/~~rpRLy4HZ9Ud-CIEyHcxIHw==/com.shzhtxcz.txbox-TdfMUunVbMT-4evNxHEAeg==/base.apk surfaced the same listed shell/install/register/log/upload classes except:
- com/shzhtxcz/txbox/utils/RootCommandExecutor was not surfaced.
- RootCommandExecutor.java was not surfaced.

A separate earlier dexdump output had shown the factory descriptor Lcom/blankj/utilcode/util/ShellUtils$1;; the focused strings scan also surfaced ShellUtils$1 in both APKs.

**Interpretation limit:** this is a difference in the output of a targeted string scan, not a definitive class-removal proof. strings can miss encoded, renamed, optimized, or otherwise represented code. The result justifies checking the actual DEX class/method inventory and call sites. It does not prove that the factory APK executed root commands, that the updated APK cannot do so, or that either APK is malicious. The previously observed install/uninstall and shell utility references remain present in both versions.


## 6. Safe-stop status and protected settings service (2026-12-27)

This section supersedes earlier pending-state notes where newer owner-provided outputs below are available.

### Runtime state confirmed by owner-provided output

- `persist.daemon12138_switch=0`.
- `init.svc.daemon12138=stopped` after the owner issued the reversible runtime stop operation.
- The subsequent process filter returned no `daemon12138`, `redroid`, `qemu`, `zerotier`, or TXCZ-named process.
- The daemon binary remains at `/system/bin/daemon12138`; it was not deleted. Its previously recorded mode is `0000`, and the init service definitions remain present. A boot-time start attempt may still be triggered by the remaining init rule; do not claim the init configuration is permanently neutralized.
- The user-updated `com.shzhtxcz.txbox` package was already disabled for user 0 in the previously captured package state.

### TXCZ settings APK and active service

Owner-provided read-only output identifies:

- APK: `/system/app/TxczSetting/TxczSetting.apk`
- Package: `com.android.tv.settings`
- Version: `3.8.1112.rk11pro`, versionCode `168`, targetSdk `30`
- Size: `11,092,719` bytes
- SHA-256: `1b1ef78aeb68063ae0fd5d901fe7beaf5f9090d79fa5b96f865d2d14522a7464`
- Active service: `com.android.tv.settings/com.shzhtxcz.txbox.service.TaitouService`
- Process: PID `919`, UID `1000`; service record reports `startRequested=true` and a `BOOT_COMPLETED` start reason.

### Safety decision

The owner explicitly requires preserving both the projector's vendor settings interface and Android's system settings interface. Therefore:

- Do not stop, disable, uninstall, clear data for, or modify `com.android.tv.settings`, `TxczSetting.apk`, or `TaitouService`.
- Do not make broad process-kill or service-stop changes.
- No further device-side changes are authorized by this status update.
- The daemon is the only confirmed component already stopped; the TXCZ user package is already disabled. The active settings service is intentionally left running because its role and dependency on the settings UI are not established.
- Future work should be limited to read-only evidence collection unless the owner separately approves a specific, reversible change after its impact is explained.

This is a status record, not proof that all potentially unwanted components have been removed or that the daemon cannot be retriggered on a later boot.
