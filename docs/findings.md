# Evidence log

**Collection date:** 2026-12-18  
**Device under examination:** One TXCZ-branded / unbranded projector, Rockchip RK3326, Android 12.  
**Method:** Owner-operated, read-only shell inspection and static string inspection.  
**Caution:** This is a single-device case study, not a prevalence study.

## 1. Device properties

Observed properties:

| Property | Observed value |
|---|---|
| SoC family | Rockchip RK3326 |
| Android release | 12 |
| Board property | `rk30sdk` |
| Product model property | `rk3326_sgo` |
| TXCZ model property | `rk3326-V12_PaoTong-daemon12138` |
| Build type | `userdebug` |
| SELinux mode | `Permissive` |

The reported manufacturer property was `Google`; this is not treated as reliable hardware-vendor attribution because Android properties can be spoofed or incorrectly populated.

## 2. daemon12138 artifact

The device file `/system/bin/daemon12138` was reported with:

- Size: 10,763,632 bytes
- Mode: `0000` (no read/write/execute permission bits)
- Owner/group: `root:shell`
- SELinux label: `u:object_r:system_file:s0`
- SHA-256: `af1ecf8fc1bf25ad10763c866233e539f907ad3d7218caeddf52a7a340d896fc`
- MD5: `6bbc6e975670a6505fa0eeac25ecc592`

The same SHA-256 and MD5 were recorded for a separately collected file named `daemon12138.bak`. That sample was identified as a 32-bit ARM EABI5 Android PIE executable, built with Go 1.19.10 for Android/ARM, GOARM=7. Embedded build metadata included channel `huang15T_v2`, version `1164`, and build time `2025.10.21.06.21.41`.

The exact MD5 was reported as present in an external GreedyRat sample listing. This is a sample-level family association, not proof that every behavior described for other GreedyRat builds applies to this exact build.

## 3. Init configuration and execution status

The following service definition was observed in `/system/etc/init/vendor.daemon12138.rc`:

```text
service daemon12138 /system/bin/daemon12138
    user root
    group root
    seclabel u:r:su:s0

on property:sys.boot_completed=1
    start daemon12138
```

The vendor init configuration included property triggers that start the service when `persist.daemon12138_switch=1` and stop it when the property is `0`.

At collection time:

- `persist.daemon12138_switch=0`
- `persist.txcz.boot.enable=1`
- `init.svc.daemon12138=restarting`

The retained init logs repeatedly reported that init attempted to execute `/system/bin/daemon12138`, received `Permission denied`, and recorded exit status 127. This is evidence of repeated failed launch attempts, not successful daemon execution. The available evidence does not establish why the service repeatedly entered the restart cycle.

## 4. TXBOX application static indicators

Package: `com.shzhtxcz.txbox`  
Observed updated version: `6.26.0816.rk7pro` (version code 546)  
Observed system version: `3.8.1014.rk7pro` (version code 537)

The updated APK's reported SHA-256 was:

`ad86d6bea017950b8fbf361f83086f5b7265449053bf2482b4fb570ac4716574`

Static string extraction from `classes.dex` exposed these class-name indicators:

- `RegisterService`
- `TaskRequest`, `TaskResponse`, `TaskModel`
- `DynamicInstallUninstallBroadcastReceiver`
- `PreInstallIntentService`
- `ShellUtils2`
- `LogService`, `LogCollectUtils`
- `NetManager$TrustAllCerts`
- `NetManager$TrustAllHostnameVerifier`

The APK also contained the strings:

- `http://api.shzhtxcz.com/`
- `http://api.shzhtxcz.com/videoadmin`
- `chmod 777`
- Android PackageInstaller and ProcessBuilder class references.

These are static indicators only. They do not prove that the corresponding code paths execute, that arbitrary commands are accepted, or that data is exfiltrated. The HTTP URL merits further protocol and endpoint investigation because it is not HTTPS.

## 5. Other package observations

- `com.rockchip.itvbox` was reported as installed with `com.shzhtxcz.txbox` as installer.
- The TXCZ OTA package `com.sszztxr.oott` was found under the system partition and was reported stopped at inspection time.
- The OTA package requests powerful system permissions. Such permissions can be normal for a privileged update component and are not, by themselves, proof of malicious behavior.

## 6. Network observation

A single socket snapshot did not show a clearly attributable GreedyRat command-and-control connection. A point-in-time snapshot cannot rule out intermittent, dormant, encrypted, or previously active communications.

No device-local IP address, MAC address, or other network identifier is included in this public report.

## 7. Confidence matrix

| Finding | Confidence | What it establishes |
|---|---|---|
| On-device daemon SHA-256 matches collected sample | High, based on reported hashes | Byte-identical file if both hash readings are accurate |
| Sample associated with GreedyRat in external sample listing | High for sample association | The hash has been listed in that family context |
| Init service definition references daemon | High | Firmware is configured to attempt service launch |
| Init logs show Permission denied / status 127 | High | Recorded launch attempts failed |
| Daemon successfully ran | Not established | No successful execution evidence |
| Active C2 connection | Not established | No attributable connection in the available snapshot |
| TXBOX is itself GreedyRat | Not established | Static class/string indicators are insufficient |
| All TXCZ / RK3326 projectors are affected | Not established | Only one device was examined |

## 8. Open questions

1. What exact code path in TXBOX contacts `api.shzhtxcz.com`?
2. What payloads are exchanged through the registration and task APIs?
3. Does TXBOX invoke `ShellUtils2` or PackageInstaller in normal operation?
4. What component installed or updated `com.rockchip.itvbox`?
5. Is the daemon launch loop caused by init trigger interactions, and does it persist across reboot?
6. Do other firmware builds contain the same daemon hash or init service?

## 9. Evidence limitations

This report is based on owner-provided terminal output and previously recorded hash calculations. The original device image, complete APK, complete log archive, and independent reproduction are not included in this repository. Findings should be revalidated before being used for incident-response or vendor-attribution decisions.


## 10. Device-wide filename search (2026-12-18)

A read-only search was run across `/system`, `/vendor`, `/product`, `/odm`, and `/data` for regular files named `*daemon12138*` or `*prebuilt*`. The only returned paths were:

- `/system/bin/daemon12138`
- `/system/etc/init/vendor.daemon12138.rc`

No additional matching regular file was found in those searched trees at the time of inspection. This is a filename-based search only: it does not rule out renamed copies, files in excluded locations, archives, deleted-but-open files, or other persistence mechanisms.


## 2026-12-18 — daemon12138 static string analysis (device)
Read-only `strings`/grep inspection of `/system/bin/daemon12138` exposed extensive Go symbols under `wg-dhcp-client/mqtt` and `wg-proxy`. Observed names include `message_handler_cmd`, `RunShApp`, `RunHideSh`, `message_handler_install`, `message_handler_port_reverse_transfer`, `do_port_reverse_transfer`, `startCloudPhone`, `stopCloudPhone`, `runCloudPhone`, `dropCloudPhone`, `runJs`, `runNewShInFor`, and HTTP/SOCKS5 proxy functions. These are strong static indicators of remote task/command handling, package installation, port forwarding, cloud-phone orchestration, and proxy functionality; strings alone do not prove reachability, successful execution, or current activity.

Additional embedded strings observed: IP `158.247.212.209` adjacent to `startHeartbeat`; URLs `https://oss.aibigdatausa.com/runapk/service.apk` and `https://cp.ketts.online/cloudPhone/pub/resendMsg`. Treat these as embedded indicators, not proof of a live connection. Earlier matching SHA-256 and family-report association remain relevant; avoid attributing every behavior in later family samples to this exact build without call-flow verification.

The binary remains non-executed. Earlier on-device observation: `/system/bin/daemon12138` mode `0000`; init repeatedly logs exec permission denied, and no process was observed in the prior process snapshot. Next static-analysis focus: extract Go build metadata/symbol offsets and inspect call relationships around heartbeat, MQTT client initialization, command handlers, and proxy startup. Do not chmod, launch, or modify init configuration.


## 2026-12-18 — Go symbol offsets and endpoint confirmation

A further read-only inspection used `strings -t x` on the on-device binary. The command lookup found `/system/bin/readelf`; the queried `go`, `gofmt`, `llvm-objdump`, `objdump`, `nm`, and `llvm-readelf` tools did not print paths.

The string-offset output included Go function-name entries at these file offsets (hex):

| Offset | Embedded Go function name |
|---|---|
| `0x7dbd21` | `wg-dhcp-client/mqtt.RunShApp` |
| `0x7dbead` | `wg-dhcp-client/mqtt.message_handler_cmd` |
| `0x7dc6cd` | `wg-dhcp-client/mqtt.message_handler_install` |
| `0x7dc911` | `wg-dhcp-client/mqtt.message_handler_port_reverse_transfer` |
| `0x7df1d5` | `wg-proxy/http.StartHttpProxy` |
| `0x7dfb09` | `main.startHeartbeat` |

Other embedded strings included the explicit URL `http://158.247.212.209/onlinedo/api/heartbeat`, the text `new_mqtt_germany_client connect to iot success`, and the previously observed APK/cloud-phone URLs. This strengthens the static evidence for heartbeat, MQTT task handling, APK installation, reverse port forwarding, and HTTP proxy functionality. The “connect to iot success” text is a program message, not independent proof that this device completed a connection.

The offsets are string-table/file offsets reported by `strings -t x`; they are not yet verified executable virtual addresses or function entry points. No disassembly or control-flow analysis has been performed. Next step is read-only ELF metadata inspection with the available `readelf` utility, followed by carefully bounded byte inspection if useful. The daemon has not been executed or modified.


## 2026-12-18 — ELF layout inspection

Read-only `readelf` inspection of `/system/bin/daemon12138` reported ELF32, little-endian, ARM, type DYN (PIE/shared-object form), entry point `0x131a44`, and 11 program headers. The executable LOAD segment begins at file offset `0x130a44`, virtual address `0x00131a44`, with file/memory size `0x537f3c`. The `.text` section begins at file offset `0x130a44`, virtual address `0x00131a44`, size `0x537c40`. The `.rodata` section is at file offset `0x04a168`, virtual address `0x0004a168`, size `0x0e68dc`. The Go build metadata section `.go.buildinfo` is at file offset `0x00a0d1b0`, virtual address `0x00a101b0`, size `0x0b10`.

The requested `readelf -Ws | grep` produced no matching output. This is consistent with Go application symbols not being present in the dynamic symbol table; it does not mean the functions are absent. Previously reported `strings -t x` offsets such as `0x7dfb09` are file offsets of embedded text, not verified function entry addresses. A Go pclntab/function-table analysis is still required to map function names to code addresses. No disassembly was performed and the daemon remains unexecuted and unmodified.

## 2026-12-18 — Go build metadata confirmation

A subsequent read-only `readelf` inspection dumped `.go.buildinfo` and the beginning of `.rodata`. The build metadata independently confirms:

- Go toolchain: `go1.19.10`
- Target: `GOOS=android`, `GOARCH=arm`, `GOARM=7`
- `CGO_ENABLED=1`
- Build timestamp: `2025.10.21.06.21.41`
- Build channel: `huang15T_v2`
- Build version: `1164`
- DHCP server build setting: `dhcp.pansy.pw:443`
- VM monitor build setting: `https://ipfly.supbox.xyz`
- Embedded ZeroTier network ID: `4afed48f95b93266`

The build command metadata contains a custom `BUILD_OS` value describing a Linux x86_64 build host; this does not conflict with the actual Go target values `GOOS=android` and `GOARCH=arm`. The ELF header independently reports ELF32, little-endian ARM, type DYN, consistent with the earlier ARM Android PIE identification.

The `.rodata` hex dump was only its first 35 lines and did not establish additional behavior. The filtered `readelf -Ws` query returned no matching dynamic symbols; this is not evidence that the Go functions are absent. Further mapping requires Go runtime function metadata/pclntab analysis or a suitable offline disassembler. The binary remains unexecuted and unmodified.


## 2026-12-18 — Additional static strings: Chromium automation and remote task handlers

A further `strings -t x` pass on `/system/bin/daemon12138` exposed additional embedded strings and Go symbol names. Available local analysis tools reported only `/system/bin/readelf`; `go`, `gofmt`, `objdump`, `llvm-objdump`, and `nm` were not found in PATH.

Observed indicators:
- Chromium automation dependencies and DevTools protocol strings: `chromedp`, `chrome_devtools_remote`, and protocol families including `Page.*`, `Network.*`, `Runtime.*`, `Input.*`, `DOM.*`, and `Debugger.*`. This supports the presence of browser automation capability in the binary; it does not establish what pages were visited or whether automation ran on this device.
- Remote task/command strings include `RunShApp`, `RunHideSh`, `message_handler_cmd`, `message_handler_install`, and server-directed execution messages such as `RunShApp ... from server ok` and `RunHideSh run it ok`. These are static indicators of remote task handling, not proof of successful execution.
- Heartbeat-related strings include `startHeartbeat` and the explicit URL `http://158.247.212.209/onlinedo/api/heartbeat`. This identifies an embedded endpoint; it does not prove a live connection.
- MQTT-related string `new_mqtt_germany_client connect to iot success` is a program log message, not evidence that this device connected.
- Additional paths include `/data/adb/prebuilt/hide/%s/test.tar`, `/data/adb/prebuilt/runsh/init_v2.sh`, `/data/adb/prebuilt/binary/custommadebin`, and `/data/adb/prebuilt/down.prop`, consistent with a staging/script/helper-binary layout.
- The output also contains proxy/network strings and cloud-phone/QEMU/Docker indicators already documented above.

The output was very large and visibly truncated in the terminal capture. The newly observed offsets (for example, `0x7db817` through `0x7dc6cd`) are string-table/file offsets, not validated function entry addresses. No disassembly or Go pclntab-based function mapping has yet been completed.

Assessment remains static-only. The earlier device-state evidence remains unchanged: init attempts to start the binary, but execution fails with permission denied because the file mode is `0000`; no running daemon process was observed in the prior process snapshot.


## 2026-12-18 — daemon12138 Go build metadata

Read-only inspection of `/system/bin/daemon12138` with `readelf -x .go.buildinfo` confirms Go build-info magic and Go version `go1.19.10`. Embedded build settings identify target `GOOS=android`, `GOARCH=arm`, `GOARM=7` (the separately embedded `BUILD_OS` string describes the x86_64 Linux build host, not the target).

Additional embedded values:
- Build timestamp: `2025.10.21.06.21.41`
- Build channel: `huang15T_v2`
- Build version: `1164`
- DHCP server setting: `dhcp.pansy.pw:443`
- VM monitor URL: `https://ipfly.supbox.xyz`
- Embedded ZeroTier network ID: `4afed48f95b93266`
- Build username: `vscode`
- Build tags include `default,huang15T_v2`
- `CGO_ENABLED=1`

The module build-info includes `chromedp`, `grab`, `gopsutil`, Eclipse Paho MQTT, and project-local/development dependencies `wg-dhcp-client`, `wg-dhcp-common`, and `wg-proxy`. The first bytes of `.rodata` do not show the Go pclntab magic, so the function table has not yet been located. `.ARM.exidx` contains ARM unwind metadata and does not itself establish malicious behavior.

Assessment: these are embedded build/configuration indicators, not proof that the configured endpoints were contacted or that the corresponding features successfully ran on this device. Continue static-only analysis; do not execute or chmod the binary.


## 2026-12-18 — Go build metadata and pclntab candidate triage

### On-device build metadata

Read-only commands: readelf -x .go.buildinfo /system/bin/daemon12138; readelf -x .rodata /system/bin/daemon12138 | head -35; readelf -x .ARM.exidx /system/bin/daemon12138.

The .go.buildinfo dump begins with Go build-info magic ff 20 47 6f and identifies Go go1.19.10. Embedded values observed:
- Target: GOOS=android, GOARCH=arm, GOARM=7; CGO_ENABLED=1.
- Build timestamp: 2025.10.21.06.21.41.
- Application build channel: huang15T_v2.
- Application build version: 1164.
- DHCP server setting: dhcp.pansy.pw:443.
- VM monitor URL: https://ipfly.supbox.xyz.
- Embedded ZeroTier network ID: 4afed48f95b93266.
- Build username: vscode.
- Build metadata also contains a GNU/Linux x86_64 / Debian build-host description; this is distinct from the Android ARM target.

Dependency metadata includes github.com/chromedp/cdproto, github.com/chromedp/chromedp, github.com/eclipse/paho.golang, github.com/cavaliergopher/grab/v3, github.com/shirou/gopsutil, and project-local wg-dhcp-client, wg-dhcp-common, and wg-proxy modules marked (devel). This supports the presence of Chromium automation, MQTT, download/system-inspection and proxy-related components in the build; dependency presence alone does not prove runtime use.

Section layout reconfirmed by readelf -S:
- .rodata: file offset 0x04a168, VA 0x0004a168, size 0x0e68dc.
- .text: file offset 0x130a44, VA 0x00131a44, size 0x537c40.
- .go.buildinfo: file offset 0xa0d1b0, VA 0x00a101b0, size 0x000b10.

### Go pclntab signature search — unresolved

A read-only grep search for byte pattern f0 ff ff ff found decimal file offsets 609096, 609376, 612476, 612696, 613136, 613336, 613376, 613396, 613516, and 613616. No hits were reported for the two other tested patterns (fa ff ff ff and fb ff ff ff).

The user inspected 32 bytes at each candidate (64 bytes at 609096) using od -Ax -tx1. All candidates begin f0 ff ff ff, but following fields differ. Examples:
- 609096: f0 ff ff ff 10 00 00 00 08 00 00 00 ...
- 612476: f0 ff ff ff 08 00 00 00 08 00 00 00 ...
- 613136: f0 ff ff ff 0c 00 00 00 0c 00 00 00 ...

Interpretation: these are byte-pattern candidates only; none has been validated as the Go pclntab header. Do not infer the Go table is absent, and do not identify a valid table from the four-byte signature alone. The earlier assumption that the next bytes must necessarily be 00 00 01 04 was too categorical. Go 1.19 ARM layout and metadata must be checked before rejecting candidates. The .rodata start and .ARM.exidx dumps do not identify pclntab by themselves.

### Function-name string offsets reconfirmed

strings -t x /system/bin/daemon12138 returned:
- 0x7dbcbb — wg-dhcp-client/mqtt.RunHideSh
- 0x7dbd21 — wg-dhcp-client/mqtt.RunShApp
- 0x7dbead — wg-dhcp-client/mqtt.message_handler_cmd
- 0x7df1d5 — wg-proxy/http.StartHttpProxy

These are offsets of function-name strings, not validated function entry addresses and not proof of execution. A later grep pattern did not return startHeartbeat; that does not negate the earlier recorded string evidence at 0x7dfb09.

### Command compatibility

The device od rejects -tx1z (od: bad -t x1z); use od -Ax -tx1. Interactive su works; avoid relying on su -c.

### Status

Build metadata is confirmed from the on-device ELF. pclntab location remains unresolved; function code addresses have not been mapped. No daemon execution, file permission changes, init edits, or network actions were performed in this step. Continue read-only and distinguish embedded capabilities/configuration from observed runtime behavior.


## 2026-12-18 — Follow-up: expanded Go signature scan and command-handler strings

### PCLNTAB byte-pattern scan

The user reran a read-only search for the byte sequence `f0 ff ff ff` in `/system/bin/daemon12138`. The first 40 decimal file offsets returned were:

`609096, 609376, 612476, 612696, 613136, 613336, 613376, 613396, 613516, 613616, 613636, 613776, 613876, 614236, 614256, 640300, 640408, 640480, 640516, 640716, 640804, 640860, 642028, 642064, 642136, 642444, 642604, 642640, 643036, 643504, 643576, 643684, 643720, 643756, 643792, 644080, 644424, 644640, 644728, 689536`.

This is a truncated list because the command used `head -40`. These are raw signature hits only, not confirmed pclntab structures. The command searched only `f0 ff ff ff`; it did not search `f1 ff ff ff` in this run. Do not treat the expanded hit count as evidence that any hit is the actual Go table. Next step remains validation against the Go 1.19 ARM pcHeader layout and plausible offsets/counts.

### Go function-name string offsets

The latest `strings -t x` output explicitly confirms:
- `0x7dbcbb` — `wg-dhcp-client/mqtt.RunHideSh`
- `0x7dbcd9` — `wg-dhcp-client/mqtt.RunHideSh.func2`
- `0x7dbcfd` — `wg-dhcp-client/mqtt.RunHideSh.func1`
- `0x7dbd21` — `wg-dhcp-client/mqtt.RunShApp`
- `0x7dbd3e` — `wg-dhcp-client/mqtt.RunShApp.func1`
- `0x7dbead` — `wg-dhcp-client/mqtt.message_handler_cmd`
- `0x7df1d5` — `wg-proxy/http.StartHttpProxy`
- `0x7dfb09` — `main.startHeartbeat`
- `0x7dfb1d` — `main.startHeartbeat.func1`

These are string-table/file offsets from `strings -t x`, not code PCs. They identify named Go functions in the binary's embedded metadata/string region but do not establish that those functions ran.

### Additional embedded operational/log strings observed

The same output included the following strings, which strengthen the static evidence for remote task execution and management flows but remain non-runtime evidence:

- Remote shell/task status text: `RunShApp from server err`, `RunShApp is over it ok`, `RunHideSh is over it ok`, `RunHideSh run it ok`, `RunHideSh run null it !! re get form server`, `RunShApp get run sh read json error`, `RunShApp get runsh from server error`, `RunShApp get null runshType from server`, `RunShApp ont run by server setting`, `RunShApp =============================== from server ok`, `get null runshType from server`, `getRunShApp run it ok`.
- APK/task status: `runsh apk install success, get to runtime`, `runsh apk uninstall success, get to runtime`, and `ImageImport`-related text.
- Script and payload paths/URLs: `https://sh.aibigdatausa.com/init_v2.sh`, `/data/adb/prebuilt/main`, `/data/adb/prebuilt/log.log`, `/data/adb/prebuilt/dns.log`, `/data/adb/prebuilt/down.prop`, `/data/adb/prebuilt/hide/%s/test.tar`, `/data/adb/prebuilt/runsh/init_v2.sh`, `/data/adb/prebuilt/binary/custommadebin`, `/data/adb/config/id`, `/data/adb/config/build.simulation.prop`, `/data/cells/cell%s-rw`, `/data/local/tmp/app.apk`, `/data/local/tmp/tmp.apk`, `/data/local/tmp/os/`.
- Remote/cloud-phone related strings: `cloudPhone_manager`, `message_clould_phone_cmd`, `phone%d id=%s create cloud phone id is ok`, `dockerCell can not from server, runsh is over!!`, and QEMU/Redroid-related strings already recorded elsewhere in this report.
- Proxy/network strings: `listen to local port(%d)`, `socks5 client without authencation`, `http proxy accept connection failure`, and `startHeartbeat to 158.247.212.209`.
- Embedded endpoint `https://sh.aibigdatausa.com/init_v2.sh` is an additional static URL indicator; presence does not prove it was downloaded or executed on this device.

### Interpretation and limitations

The new output reconfirms the presence of remote-shell handler names, server-directed execution/status messages, APK install/uninstall status strings, script staging paths, heartbeat function names, and proxy-related strings. This is consistent with the previously documented remote-management/proxy/cloud-phone capabilities. It does not prove that any command was received, any APK/script was installed, or any network endpoint was contacted. The current init evidence still indicates failed execution attempts due to `/system/bin/daemon12138` mode `0000` and `execv` permission denied; no successful daemon process was observed in the earlier process snapshot.

All commands in this step were read-only. No daemon execution, permission change, init edit, deletion, or network action was performed.


## 2026-12-18 — Go 1.19 ARM pclntab format correction and next validation

Authoritative Go source confirms the pclntab magic for Go 1.18 through Go 1.19 is `0xfffffff0`, represented in this little-endian ARM binary as bytes `f0 ff ff ff`. Go 1.20 and later use `0xfffffff1`. Source: Go `internal/abi/symtab.go` documents the version mapping (https://go.dev/src/internal/abi/symtab.go); Go runtime validates `pad1=0`, `pad2=0`, `minLC=PCQuantum`, and `ptrSize=PtrSize` (https://go.dev/src/runtime/symtab.go).

Important architecture correction: this binary is `GOARCH=arm`, not `arm64`. Go ARM uses `PtrSize=4` and `PCQuantum/MinLC=4` (Go architecture definition: https://go.googlesource.com/go/+/master/src/cmd/internal/sys/arch.go). Therefore the expected first 8 bytes of a valid Go 1.19 ARM pcHeader are:

`f0 ff ff ff 00 00 04 04`

The earlier illustrative expectation `00 00 01 04` was incorrect for this ARM target; `minLC` must be 4. The already inspected candidate offsets (e.g. 609096, 612476, 613136) had nonzero bytes immediately after the magic and therefore do not match this expected header prefix. They are false positives for the pcHeader, not evidence that pclntab is absent. The full set of `f0` hits has not yet been exhaustively filtered.

Next read-only test: iterate all occurrences of `f0 ff ff ff`, inspect the first 8 bytes at each offset, and print only those matching `f0 ff ff ff 00 00 04 04`, followed by 64 bytes for structural validation. A matching 8-byte prefix is necessary but not sufficient; validate subsequent counts and offsets before calling it the real pcHeader.


## 2026-12-18 — Valid Go 1.19 ARM pcHeader candidate identified

A read-only scan found a strong Go 1.18/1.19 pclntab pcHeader candidate at file offset `7,483,336` (`0x722fc8`). Its first eight bytes are `f0 ff ff ff 00 00 04 04`, matching Go 1.18–1.19 magic, zero padding, ARM instruction quantum 4, and 32-bit pointer size 4.

The 32-bit ARM pcHeader fields decode as:
- `nfunc = 0x32b7 = 12,983` (32-bit `int`)
- `nfiles = 0x034b = 843` (32-bit `uint`)
- `textStart = 0x00131ae4`
- `funcnameOffset = 0x28`
- `cuOffset = 0x000bcdf0`
- `filetabOffset = 0x000c1fb0`
- `pctabOffset = 0x000ccb68`
- `pclnOffset = 0x001e9ed0`

This is internally plausible: `textStart` lies near the executable `.text` VA range, and the table offsets are ordered and within the binary's size when added to the pcHeader file offset. This is now a strong pcHeader identification, pending cross-validation of the referenced tables and actual function entries. The previous interpretation of `nfunc`/`nfiles` as 64-bit fields was incorrect for this 32-bit ARM target; Go's runtime struct uses architecture-sized `int`, `uint`, and `uintptr` fields. Go 1.19 parser source documents pointer-sized decoding and Go 1.18 magic: https://sources.debian.org/src/golang-1.19/1.19.8-2/src/debug/gosym/pclntab.go ; Go runtime pcHeader layout: https://go.googlesource.com/go/%2B/c29be2d41c6c3ed78a76b4d8d8c1c22d7e0ad5b7/src/runtime/symtab.go.

Next validation is read-only: inspect the referenced offsets (`pcHeader + funcnameOffset`, `+cuOffset`, `+filetabOffset`, `+pctabOffset`, `+pclnOffset`) and confirm that the pcln/function table contains monotonically increasing PCs and valid function-data offsets. Do not yet label individual file offsets as function entry points.


## 2026-12-18 — Cross-validation of Go pclntab tables

The candidate pcHeader at file offset `0x722fc8` was cross-validated by reading all five referenced regions using the decoded 32-bit ARM offsets:
- `funcname` at file offset `0x722ff0` begins with readable Go symbol strings: `internal/cpu.Initialize`, `internal/cpu.doinit`, `internal/cpu.isSet`.
- `cutab` at `0x7dfdb8` contains plausible 32-bit compilation-unit table values.
- `filetab` at `0x7e4f78` contains source paths including `/usr/local/go/src/internal/cpu/cpu.go`.
- `pctab` at `0x7efb30` contains plausible PC-value table bytes.
- `pclntable`/functab at `0x90ce98` begins with plausible 8-byte `{entryoff, funcoff}` records: `{0, 0x195bc}`, `{0x15c, 0x19608}`, `{0x1ac, 0x1965c}`, etc.

This cross-consistency strongly confirms the Go 1.19 ARM pcHeader and its table offsets. The first function's PC is derived from `textStart + entryoff` (with entryoff 0), but its name still needs to be resolved through the `_func` record at the pclntable-relative `funcoff`. Do not equate raw functab `funcoff` with a file offset; it is relative to the pclntable data base. Next step: inspect `_func` records at `pclntable_file_offset + funcoff`, decode `nameOff`, then read the corresponding NUL-terminated function-name strings from `funcname`.


## 2026-12-18 — Correction: functab vs _func record offsets

Correction to the previous suggested shell command: the five decimal offsets previously supplied (9,591,892 etc.) were not the first five `_func` record locations. The actual functab begins at file offset `0x90ce98` (9,490,072). Each 8-byte functab entry is `{entryoff uint32, funcoff uint32}`. The first five entries observed in the user's dump decode as:
1. entryoff `0x00000000`, funcoff `0x000195bc` => `_func` record file offset `0x926454` (9,593,940)
2. entryoff `0x0000015c`, funcoff `0x00019608` => `_func` record file offset `0x9264a0` (9,594,016)
3. entryoff `0x000007c4`, funcoff `0x00019654` => `_func` record file offset `0x9264ec` (9,594,092)
4. entryoff `0x0000085c`, funcoff `0x0001969c` => `_func` record file offset `0x926534` (9,594,164)
5. entryoff `0x00000930`, funcoff `0x000196e4` => `_func` record file offset `0x92657c` (9,594,236)

The prior command output at offsets 9,591,892 etc. is not used as evidence for those first five function records. Next read the corrected `_func` record locations and decode their nameOff fields according to Go 1.19 ARM `_func` layout.


## Final runtime-state check — 2026-12-18

Latest read-only device output:
- `/system/bin/daemon12138` exists; size 10,763,632 bytes; mode `----------` (000); owner/group `root:shell`; timestamp 2009-01-01.
- `init.svc.daemon12138=restarting`.
- `persist.daemon12138_switch=0`.
- `ps -A | grep daemon12138` returned no process.
- Recent init logs repeatedly report `cannot execv('/system/bin/daemon12138') ... Permission denied`, followed by service exit status 127 and process-group cleanup. The captured attempts recur at five-second intervals.
- Conclusion: at the time of this check, init repeatedly attempts to start the service but execution fails; no running daemon process was found. This does not establish successful malware execution or current botnet participation.
- Preserve the current state. Do not chmod/execute the binary or edit init configuration during this investigation. Keep the device off sensitive networks pending a backed-up remediation decision.


## 2026-12-18 — Owner correction: mode 000 is a deliberate mitigation

The owner clarified that the current mode `000` on `/system/bin/daemon12138` was deliberately applied during earlier remediation performed with another AI assistant, and that some files were also deleted. Therefore, the mode-000 state must not be described as an original firmware safeguard or as an automatically occurring vendor setting.

The latest terminal output is post-intervention evidence:
- The file remains present, size 10,763,632 bytes, owner/group `root:shell`, mode `000`.
- `init.svc.daemon12138=restarting`; `persist.daemon12138_switch=0`.
- No daemon process appears in the supplied `ps` output.
- Init repeatedly attempts `execv`, receives `Permission denied`, and records exit status 127, with retries about every five seconds.

Interpretation: the owner-applied execute-permission block prevents the init launch attempts from successfully executing this binary at the time of the check. The restart state reflects init's repeated failed attempts; it is not evidence of a currently running daemon. The original pre-remediation permission state and the exact list of deleted files must be reconstructed from the owner's change history; do not infer them from the current mode.

## 2026-12-18 — External cross-case comparison: XLab and independent HY-series device notes

QiAnXin XLab's 2026-11-30 GreedyRat report explicitly lists the HY320 projector running TXCZ firmware among affected device types and includes MD5 `6bbc6e975670a6505fa0eeac25ecc592` in its GreedyRat sample IOC list. This is an exact MD5 match to the examined `daemon12138` sample. The report also describes a separate A95X F3 Air firmware-update case containing a `daemon12138` sample, while explicitly stating that XLab could not reproduce the update path or determine whether a vendor update server was compromised or a vendor was involved.

A separate public owner-maintained research note, BruBread/Hy300-Root `MALWARE_FINDINGS.md`, reports the same daemon SHA-256 `af1ecf8fc1bf25ad10763c866233e539f907ad3d7218caeddf52a7a340d896fc`, the same `/system/etc/init/vendor.daemon12138.rc` service definition, and observations involving `/data/adb/prebuilt`. That author reports the directory reappearing empty after deletion and a short daemon runtime on their own device, but explicitly labels the dropper conclusion as an unproven hypothesis. These observations belong to that separate device and must not be attributed to the examined projector without local evidence.

Sources:
- QiAnXin XLab, GreedyRat technical report: https://blog.xlab.qianxin.com/greedyrat-turns-android-tv-boxes-into-a-money-printing-cloud-phone-farm-proxyjacking-empire/
- The Hacker News coverage of XLab findings: https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html
- Independent owner notes: https://opencode.terrychan.org/BruBread/Hy300-Root/blob/main/MALWARE_FINDINGS.md

Confidence and limitations:
- Exact MD5 match to XLab IOC list: high confidence for sample/family association.
- HY320 + TXCZ device-family overlap: high confidence as reported by XLab.
- Same SHA-256/init/prebuilt path in independent owner notes: strong cross-case corroboration, but it is not an independent laboratory validation.
- Actual C2 activity, proxy traffic, successful remote task execution, and vendor intent on this specific device: not established.
