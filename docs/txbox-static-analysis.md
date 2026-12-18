# TXBOX 546 static-analysis worklist

**Package:** `com.shzhtxcz.txbox`  
**Updated version:** `6.26.0816.rk7pro` (code 546)  
**Updated APK SHA-256:** `ad86d6bea017950b8fbf361f83086f5b7265449053bf2482b4fb570ac4716574`

## What is directly observed

Static extraction from `classes.dex` returned the following class-name or API indicators:

- Device registration: `RegisterService`
- Task data structures: `TaskRequest`, `TaskResponse`, `TaskModel`
- Package events and installation: `DynamicInstallUninstallBroadcastReceiver`, `PreInstallIntentService`, `PackageInstaller`
- Shell helper: `ShellUtils2`
- Logging: `LogService`, `LogCollectUtils`
- TLS helper names: `NetManager$TrustAllCerts`, `NetManager$TrustAllHostnameVerifier`
- Process execution references: `ProcessBuilder`
- Permission string: `chmod 777`
- API strings: `http://api.shzhtxcz.com/`, `http://api.shzhtxcz.com/videoadmin`

These are string/class references, not proof that the code executes. In particular, do not call TXBOX malware or GreedyRat based on these observations alone.

## Questions to answer

1. Manifest: What permissions, exported activities/services/receivers, boot receivers, and foreground services are declared?
2. Registration: Which method invokes `RegisterService`; what device fields are collected; are identifiers hashed or transmitted raw?
3. Task protocol: Where are `TaskRequest` and `TaskResponse` serialized; what task types are accepted; is there authentication/signature validation?
4. Shell execution: Is `ShellUtils2` called from network-controlled code? Which arguments reach ProcessBuilder/Runtime.exec? Is there an allowlist?
5. Package management: Which code path invokes PackageInstaller or install/uninstall APIs? Does it install only signed vendor packages or arbitrary downloaded APKs?
6. Logging: What files/logs are collected and uploaded? Are secrets or personal data included?
7. TLS: Are trust-all certificate and hostname-verifier classes actually attached to the HTTP client? Does the endpoint use cleartext HTTP?
8. Update attribution: What component updated TXBOX from system version 537 to data version 546, and what initiated that update?

## Recommended static workflow

- Preserve the APK hash and package metadata before analysis.
- Pull a private copy for local analysis; do not commit the APK.
- Decode the manifest and resources using a trusted offline tool.
- Decompile DEX with JADX or an equivalent static-analysis tool.
- Search for call sites of the classes above, then trace data flow from network responses into shell/package APIs.
- Record class/method names and small sanitized excerpts, not whole proprietary source dumps.
- Validate signing certificate identity across system APK 537 and updated APK 546.
- Treat obfuscation, dead code, reflection, and native/dynamic code as limitations.

## Safe next command on device

If already at a root shell, this read-only command lists the APK manifest-related package metadata available through Android's package manager:

```sh
dumpsys package com.shzhtxcz.txbox
```

For the next session, prefer obtaining the APK privately and doing offline static analysis rather than repeatedly grepping strings on-device. Do not run the app in a connected environment merely to observe behavior.

## Additional DEX string-scan result (2026-12-18)

A follow-up `strings` scan of the updated APK returned these additional indicators:

- `doTask`, `apkInstall`, `downThenInstall`, `allowInstallApk`
- `EXEC_CMD` and `CommandResult`
- `boxSerial`
- `com.shzhtxcz.txcz.action.register`
- `InstallResultReceiver` and `UnInstallResultReceiver`

The output also included Android/Java library strings such as generic `register`, `tasks`, `serial`, `PackageInstaller` and `ProcessBuilder`. These generic strings must not be interpreted as proof of a TXBOX-specific remote-control path.

**Assessment:** the new names strengthen the case for investigating task dispatch, command execution, device registration, and package installation code paths. They still do not establish that server-supplied commands reach a shell, that arbitrary APKs are installed, or that identifiers/logs are uploaded. Static call-site and data-flow analysis remains necessary.

**Terminal note:** the command completed despite Android terminal line-wrapping/scrollback artifacts. The output was truncated to the first 180 matching lines, so absence of a string from this output is not evidence that it is absent from the DEX.
## Focused DEX string scan (2026-12-18)

A second read-only scan of the updated APK returned these application-relevant strings:

- API bases/paths: `http://api.shzhtxcz.com/`, `http://api.shzhtxcz.com/videoadmin`, `videoadmin/tv/upload/problem1`, `videoadmin/tv/upload/problemdate`
- Device-identifier method names: `getDeviceId`, `getIMEI`, `getImei`, `getMacAddress`, `getMacAddressByFile`, `getMacAddressByInetAddress`, `getMacAddressByNetworkInterface`, `getMacAddressByWifiInfo`, `getSerial`, `getUniqueDeviceId`, `getUniqueDeviceIdReal`
- Serial-related strings: `boxSerial`, `mygod_serial`, `ro.serialno`
- Command-related strings: `EXEC_CMD`, `exec_cmd`, `val$commands`, `commandResult`
- Upload/log/package strings: `uploadApk`, `uploadlog`, `readUploadLog`, `getUploadAppInfo`, `upload error`, `upload success`, `apkInstall`, `downThenInstall`, `xapkInstall`, `allowInstallApk`, `doTask`
- Registration-related strings: `RegisterService`, `isRegistered`, `testRegisterService`, `com.shzhtxcz.txcz.action.register`

**Interpretation:** this is stronger evidence that TXBOX contains code or dependencies related to device identifiers, task/command handling, logging, APK operations, and an HTTP API. The `get*` names do not prove values are collected; `upload*` names do not prove data is transmitted; command markers do not prove untrusted server input reaches a shell. Some strings may be unused, test-only, library-derived, or dead code. The cleartext HTTP endpoint is a transport-security concern if it is used for sensitive requests.

**Next analysis:** inspect the manifest and decompiled call paths. Prioritize whether `RegisterService` sends identifiers, whether `EXEC_CMD` is parsed from a server response and passed to `ShellUtils2`/`ProcessBuilder`, whether upload methods transmit logs/APKs, and whether TLS trust-all helpers are attached to the actual HTTP client. Do not perform live command injection or execute received commands.
## Package-manager permission and component inspection (2026-12-18)

`dumpsys package com.shzhtxcz.txbox` output filtered for permissions/components showed:

### Requested permissions
- `INTERNET`, `READ_PHONE_STATE`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE`, `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, `REQUEST_INSTALL_PACKAGES`, `PACKAGE_USAGE_STATS`, `SET_ACTIVITY_WATCHER`.

### Install-granted permissions visible in the package dump
- High-impact entries include `INSTALL_PACKAGES`, `DELETE_PACKAGES`, `MANAGE_EXTERNAL_STORAGE`, `READ_LOGS`, `READ_PRIVILEGED_PHONE_STATE`, `QUERY_ALL_PACKAGES`, `INJECT_EVENTS`, `WRITE_SECURE_SETTINGS`, `REBOOT`, `FORCE_STOP_PACKAGES`, `INTERACT_ACROSS_USERS_FULL`, and `MASTER_CLEAR`.
- Several additional system/privileged permissions were shown as granted. This is consistent with a privileged/system-integrated package on this firmware, but does not by itself demonstrate misuse.
- Runtime permissions shown as granted include phone state, storage, location (including background), camera, microphone, contacts, and Bluetooth permissions. The filtered output includes package dump sections more than once; avoid treating repeated lines as distinct grants.

### Resolved components
- Receivers include `NewOnLineOrOffLineReceiver`, `UsbBroadcastReceiver`, `InstallResultReceiver`, `UnInstallResultReceiver`, and `TxBroadcastReceiver`.
- `NewOnLineOrOffLineReceiver` is associated with `android.intent.action.BOOT_COMPLETED` and vendor action `android.intent.action.txcz.BOOT_COMPLETED`.
- `TxBroadcastReceiver` listens for `com.txcz.myapplication.NewBlueReceiver`.
- Services include `RegisterService`, `LogService`, and `com.blankj.utilcode.util.MessengerUtils$ServerService`.

**Assessment and limitations:** the package manager's resolver tables show registered component/action associations; this filtered output does not provide a complete manifest declaration or reliably establish each component's `exported` status. Boot receiver association indicates a boot-event path exists, not that every boot run succeeds. Permission grants and service declarations establish capability/configuration, not actual behavior. Next inspect the decoded manifest for `exported`, `enabled`, `permission`, intent filters, and process attributes; then trace service entry points and call sites offline.

**Safety:** do not disable these components or revoke permissions yet; determine dependencies and recovery options first.
## TaitouService observation (2026-12-18)

`dumpsys activity services com.shzhtxcz.txbox` returned an active ServiceRecord:
- Component: `com.android.tv.settings/com.shzhtxcz.txbox.service.TaitouService`.
- Owning package/process: `com.android.tv.settings`.
- APK path: `/system/app/TxczSetting/TxczSetting.apk`.
- UID: `1000`.
- `startRequested=true`, `stopIfKilled=false`, `callStart=true`, `lastStartId=2`.
- `recentCallingPackage=com.android.tv.settings`; boot-completed appears as the temporary allowlist reason in the service start metadata.

Important distinction: the class namespace contains `com.shzhtxcz.txbox`, but the component's owning package is `com.android.tv.settings`. This is not evidence that the service belongs to the standalone `com.shzhtxcz.txbox` package. It suggests TXCZ-related functionality is integrated into the privileged settings APK.

A subsequent `ps -A | grep -iE 'txbox|shzhtxcz'` produced no matching line. This does not invalidate the ActivityManager ServiceRecord; process listing and service dump may differ in timing and process-name matching. Verify with exact process name/UID and inspect the settings APK manifest and service implementation before drawing conclusions.

Do not stop or disable `TaitouService` during investigation.
### Follow-up: TxczSetting APK and process verification (2026-12-18)

User ran a combined check. `ps -A | grep -iE 'tv.settings|906'` returned `system 906 ... S com.android.tv.settings`, confirming the settings process was present at the time of inspection (PID 906, UID 1000). `ls -l` confirmed `/system/app/TxczSetting/TxczSetting.apk` exists, size 11,092,719 bytes, owner root:root, mode `-rw-r--r--`.

The `dumpsys package com.android.tv.settings | grep ... TaitouService` portion returned no matching line. This is inconclusive: the package dump filter did not expose a matching line; it does not prove the service class is absent from the APK. Next inspect DEX strings and the full ActivityManager service record.
### TaitouService class confirmed in TxczSetting DEX (2026-12-18)

User ran `unzip -p /system/app/TxczSetting/TxczSetting.apk classes.dex | strings | grep ... TaitouService` and obtained the DEX descriptor `Lcom/shzhtxcz/txbox/service/TaitouService;` plus `TaitouService.java`. This confirms the service class is compiled into the `TxczSetting.apk` DEX.

The same command's ActivityManager dump again showed an active `ServiceRecord` for component `com.android.tv.settings/com.shzhtxcz.txbox.service.TaitouService`, owned and run by package/process `com.android.tv.settings` (UID 1000, PID 906 at earlier check), with `startRequested=true`, `stopIfKilled=false`, and `callStart=true`.

Assessment: TXCZ-namespaced service code is embedded in the privileged `com.android.tv.settings` system APK and is currently represented as an active started service. This is stronger evidence of firmware-level integration than a standalone app class string. It does not by itself establish what the service does, whether it communicates externally, or whether its component is exported. Next inspect the installed package's service declaration (`cmd package dump` / manifest XML) and decompile or disassemble the `TaitouService` class to trace its `onCreate`, `onStartCommand`, receivers, network calls, and command execution.
### TaitouService package-dump attempt and service usage statistics (2026-12-18)

`cmd package dump com.android.tv.settings | grep -i -A15 -B5 TaitouService` returned `(nothing)` for that filter. The accompanying output included ActivityManager service/task and BatteryStats sections; do not interpret those sections as output of the package-dump command or as manifest metadata.

New corroborating observations in the supplied ActivityManager/BatteryStats output:
- The active ServiceRecord remains `com.android.tv.settings/com.shzhtxcz.txbox.service.TaitouService`, running in `com.android.tv.settings`.
- The recent task contains `com.android.tv.settings/com.shzhtxcz.txbox.MainActivity`.
- BatteryStats lists `TaitouService` with `Running count 1`, `Started count 1` in one aggregate, and other historical aggregates show multiple starts/launches (for example `Starts: 8, launches: 6`).
- `MyDreamService` is also listed under the same TXCZ namespace.

Interpretation: the service has repeated start/launch history in BatteryStats and an active ActivityManager record; it is not merely a dormant DEX string. BatteryStats counters are aggregated historical usage, not a precise live uptime or proof of network activity. The package dump did not reveal `exported` or `permission`, so those properties remain unknown. Next inspect the APK manifest directly (e.g. extract `AndroidManifest.xml` and decode binary XML) and inspect the `TaitouService` / `MyDreamService` implementation and call sites.

### Binary manifest extraction attempt (2026-12-18)

User extracted the binary Android manifest from `/system/app/TxczSetting/TxczSetting.apk` to `/data/local/tmp/txcz_manifest.bin`. The file exists and is 17,944 bytes. Checks for `aapt` and `apktool` returned no executable paths, suggesting neither decoder is installed in the device shell.

The manifest has **not** yet been decoded. Therefore `TaitouService`'s manifest attributes (`exported`, `enabled`, `permission`, process, intent filters) remain unknown. Do not infer them from the ActivityManager record or DEX strings.

Next: check for alternative local tools (`aapt2`, `apkanalyzer`, `jadx`, `dexdump`, `busybox`, `python`) and, if none are available, pull the APK privately for offline manifest/DEX analysis. Do not modify the system APK or service.


### On-device analysis tool discovery (2026-12-18)

A PATH check on the projector found:
- `/apex/com.android.art/bin/dexdump`
- `/system/bin/busybox`

No executable path was returned for `aapt`, `aapt2`, `apktool`, `apkanalyzer`, `jadx`, `python`, or `python3`. Next determine the DEX inventory and `dexdump` usage before attempting a targeted class dump. No APK or system files were modified.


### DEX inventory and dexdump capability (2026-12-18)

`TxczSetting.apk` contains one DEX entry: `classes.dex`, 7,697,584 bytes. On-device `dexdump` is available at `/apex/com.android.art/bin/dexdump`; its help confirms support for code disassembly (`-d`), header output (`-f`/`-h`), and XML/plain layouts. No disassembly has been run yet. Next extract the DEX to `/data/local/tmp`, generate a textual dump, and locate the `TaitouService` class and method declarations before deciding whether targeted code disassembly is needed.


### TaitouService DEX class structure (2026-12-18)

Offline `dexdump` output confirms `Lcom/shzhtxcz/txbox/service/TaitouService;` is a public class in `/system/app/TxczSetting/TxczSetting.apk`, extends Android `Service`, and implements `android.hardware.SensorEventListener`. Its fields include `accelerometerSensor`, `sensorManager`, `angleArr`, `diffArr`, `currentZoom`, `diffPxChange`, and `zoomChange`. This suggests a projector sensor/angle/zoom-related function (e.g. image alignment or keystone-related behavior), but that interpretation is provisional. This class-level evidence does not indicate network activity or remote command execution. Next inspect the complete method-name list and then disassemble only relevant lifecycle/sensor methods.
