# Research timeline and continuity record

**Last updated:** 2026-12-19  
**Purpose:** Preserve the investigation state across ChatGPT context limits. This is a curated summary of the owner's supplied terminal output and earlier analysis, not a substitute for original forensic evidence.

## 1. Device identification

The examined device is a projector using Rockchip RK3326 and Android 12. Reported properties:

| Property | Value |
|---|---|
| `ro.txcz.model` | `rk3326-V12_PaoTong-daemon12138` |
| `ro.product.board` | `rk30sdk` |
| `ro.product.model` | `rk3326_sgo` |
| `ro.product.manufacturer` | `Google` (untrusted property; not proof of Google manufacture) |
| Android release | `12` |
| Build type | `userdebug` |
| Build fingerprint | `Google/rk3326_sgo/rk3326_sgo:12/SQ3A.220705.003.A1/eng.20251209.085739:userdebug/release-keys` |
| Build host/user | `txczhost2` / `txcz` |
| SELinux | `Permissive` |
| Root | Confirmed via `su 0 id` |

Other reported properties include `ro.fota.oem=txcz_RK356X_12.0` and `persist.sys.txcz.buildmodel=Smart_Projector`. The RK356X string conflicts with the reported RK3326 SoC and should be treated as a firmware property, not hardware proof.

## 2. daemon12138 sample and on-device match

A collected archive `daemon12138.bak.zip` contained `daemon12138.bak`:

- Size: 10,763,632 bytes
- SHA-256: `af1ecf8fc1bf25ad10763c866233e539f907ad3d7218caeddf52a7a340d896fc`
- MD5: `6bbc6e975670a6505fa0eeac25ecc592`
- ELF: 32-bit ARM EABI5 PIE, Android API 24
- Go: 1.19.10, GOOS android, GOARCH arm, GOARM=7
- Build time: `2025.10.21.06.21.41`
- Build channel/version: `huang15T_v2` / `1164`
- Stripped binary.

The device file `/system/bin/daemon12138` was reported with the exact same SHA-256 and MD5, establishing byte identity if the reported hash collection was accurate.

Static strings/dependencies previously extracted from the sample included Go packages and capabilities associated with DHCP/proxying, MQTT, browser automation, system/process monitoring, downloading, and cloud-phone orchestration. Indicators included references to `wg-dhcp-client`, `wg-dhcp-common`, `wg-proxy`, `chromedp`, `paho.golang`, `gopsutil`, and `grab`. Monetization/proxy-related strings included `pawns`, `repocket`, `honeygain`, `earnfm`, and `bitping`.

External threat-intelligence material associates the exact sample hash with the GreedyRat family. A separate report describes broader family capabilities, including proxy forwarding, remote task/shell execution, APK installation, port forwarding, DDoS/ad-click fraud, and QEMU/Redroid/Docker cloud-phone functions. Do not assume every behavior described for a different version/build is proven for this exact v1164 sample.

## 3. On-device daemon state and init behavior

Observed file:

- Path: `/system/bin/daemon12138`
- Size: 10,763,632 bytes
- Initial observed mode before owner intervention: `0755` (`-rwxr-xr-x`).
- Later mitigation mode: `0000` (`----------`), deliberately applied by the owner with Gemini; not the original firmware permission.
- Owner/group: `root:shell`
- SELinux label: `u:object_r:system_file:s0`
- Reported timestamp: 2009-01-01.

System init file `/system/etc/init/vendor.daemon12138.rc`:

```text
service daemon12138 /system/bin/daemon12138
    user root
    group root
    seclabel u:r:su:s0

on property:sys.boot_completed=1
    start daemon12138
```

Vendor init file `/vendor/etc/init/hw/init.rk30board.rc` contains:

```text
on property:persist.daemon12138_switch=1
    start daemon12138
on property:persist.daemon12138_switch=0
    stop daemon12138
```

Reported properties/state:
- `persist.daemon12138_switch=0`
- `persist.txcz.boot.enable=1`
- `init.svc.daemon12138=restarting` at some collection points.
- `init.svc_debug_pid.daemon12138=2458` was observed once; this does not prove a live process.

After the owner-applied `chmod 0000`, logs showed init start attempts failing with `Permission denied` / status 127 and retries at roughly five-second intervals. A later process-list check found no matching process. The Gemini transcript separately records a pre-mitigation root process (PID 855) after standby, before the mode change.

Interpretation: the firmware has a service definition and attempts to launch the file, but the recorded launch attempts failed because execution was denied. No successful daemon runtime has been demonstrated. The apparent interaction between the unconditional `sys.boot_completed=1` trigger and the vendor property stop trigger needs careful init-event analysis; do not oversimplify it as proof that the property switch is ineffective in all circumstances.

## 4. Startup persistence checks

- `/data/adb/service.d` and `/data/adb/post-fs-data.d` were reported absent.
- `/data/adb/prebuilt` exists but was reported empty (no files found in the inspected depth).
- Searches for daemon/C2/monetization strings in selected `/system/etc`, `/vendor/etc`, `/data/adb`, and `/data/local` paths did not reveal additional obvious references in the output supplied.
- A broad recursive grep over `/system`, `/vendor`, and `/odm` returned no visible result in one attempt; that run may have been affected by terminal paste/output issues. It is not evidence that references do not exist.
- SELinux is `Permissive`, which is an independent security weakness; do not switch to Enforcing without validating vendor policy and boot behavior.

## 5. Package observations

### TXBOX: `com.shzhtxcz.txbox`

System APK:
- `/system/app/txczbox/txczbox.apk`
- Version `3.8.1014.rk7pro`, version code 537
- SHA-256 `e1224e200c094e41139f929b57e06b335560cd850299dbccfad18ed30b6e7b38`

Updated APK:
- `/data/app/~~rpRLy4HZ9Ud-CIEyHcxIHw==/com.shzhtxcz.txbox-TdfMUunVbMT-4evNxHEAeg==/base.apk`
- Version `6.26.0816.rk7pro`, version code 546
- SHA-256 `ad86d6bea017950b8fbf361f83086f5b7265449053bf2482b4fb570ac4716574`
- Size reported: 2,244,904 bytes
- Last update reported: 2026-12-18 03:55:09
- Package manager listed TXBOX itself as installer for the updated package. This does not establish who initiated the update or why.

The updated APK was reported to contain one `classes.dex` (~2.88 MB), JSON assets, and no `lib/` native library entries in the inspected listing.

Static strings/classes found:
- `RegisterService`
- `TaskRequest`, `TaskResponse`, `TaskModel`
- `DynamicInstallUninstallBroadcastReceiver`
- `PreInstallIntentService`
- `ShellUtils2`
- `LogService`, `LogCollectUtils`
- `NetManager$TrustAllCerts`
- `NetManager$TrustAllHostnameVerifier`
- `PackageInstaller`, `ProcessBuilder`, `chmod 777`
- URLs `http://api.shzhtxcz.com/` and `http://api.shzhtxcz.com/videoadmin`.

These indicate areas to investigate, not proven behavior. The presence of trust-all helper classes does not prove they are used; the presence of ProcessBuilder or ShellUtils2 does not prove remote arbitrary command execution. The HTTP API endpoint warrants protocol and traffic review.

### Other packages

- `com.rockchip.itvbox` was reported installed by `com.shzhtxcz.txbox`; installation attribution is not proof of malicious reinstall behavior.
- `com.aispeech.tvui`, `com.bozee.usbdisplay`, `com.oranth.accessibility`, and `com.shzhtxcz.txbox.launcher` appeared in package checks.
- TXBOX, ITVBox, and Oranth packages were reported in disabled-package listings at one stage. Package state output needs exact per-user interpretation; avoid inferring runtime behavior from package presence alone.

### TXCZ OTA: `com.sszztxr.oott`

- System APK path: `/system/app/txcz_ota/txcz_ota.apk`
- Version: `1.0.0506.rk7pro`
- SHA-256: `94a0b30e56d4d9428c01beb8c82c755279d242d20f35c854891f272868e30a61`
- Reported components include `BootBroadcastReceiver` and `TxUpdateService`.
- Privileged permissions include update-related package install/delete, reboot/recovery, and Internet permissions.
- Observed `stopped=true` and user-disabled state at inspection time.
- These permissions may be normal for an OTA updater; no malicious OTA action was demonstrated.

## 6. Network and family indicators

Strings previously extracted from the daemon sample included:
- `dhcp.pansy.pw:443`
- `https://ipfly.supbox.xyz`
- `https://api.aibigdatausa.com/onlinedo/api/heartbeat`
- `https://cp.ketts.online/cloudPhone/pub/resendMsg`
- `https://oss.aibigdatausa.com/runapk/service.apk`
- `https://sh.aibigdatausa.com/redroid_2025_05_16.tar`
- ZeroTier network ID `4afed48f95b93266`
- MQTT/remote task handler strings such as `RunShApp`, `RunHideSh`, `message_handler_cmd`, `message_handler_install`, and `message_handler_port_reverse_transfer`.

A separate threat-intelligence report discussed MQTT C2 infrastructure including `38.46.222.130:1884` and topics `devices/all` / `devices/<device ID>`. This is family-level context and has not been observed as a live connection from this device. Do not treat all listed infrastructure as current or necessarily used by this exact sample.

An instantaneous socket snapshot did not show a clearly attributable C2 connection. This does not exclude intermittent or past activity.

## 7. ChatGPT continuity

The owner supplied three ChatGPT share links for older parts of the investigation. The share contents could not be retrieved in the assistant session. The owner was advised to export those chats as PDFs or paste the text. If PDFs are later uploaded, inspect them through the Files workflow and integrate any new facts into this timeline, preserving contradictions and dates.

## 8. Repository continuity and related work

This repository is `sefaydwn/txcz-projector-security`. A previous copy of the project was retained in `sefaydwn/open-source-lab` under `projects/txcz-projector-audit/` as a backup. Do not delete the backup until the owner explicitly requests it and migration integrity is rechecked.

The owner wants a durable record so the investigation can resume without repeating completed work. Update this repository after meaningful findings; do not create a new repo or restart the analysis unless requested.


## 2026-12-19 — Bugjaeger logcat

Sanitized review: [logcat-analysis-2026-12-19.md](logcat-analysis-2026-12-19.md). The 7,457-line export records 160 `daemon12138` init attempts, all failing with `Permission denied` / status 127 at roughly five-second intervals. It also records successful DoT queries, unauthenticated ADB transport state, Bugjaeger/scrcpy-consistent diagnostics, and audit loss up to `9735`. Raw log omitted from the public repository because it contains device/network identifiers.
