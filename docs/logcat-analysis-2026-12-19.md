# 📟 Logcat review — 2026-12-19

**Source:** Bugjaeger export, uploaded as `log.zip`  
**Archive contents:** one file, `log.txt`  
**Log size:** 1,070,045 bytes · **Lines:** 7,457  
**SHA-256 of extracted `log.txt`:** `9f5ec95380f611ff6cdbb870cab58d70088554a4c51d617586f0adf403efdd5f`  
**Observed log interval:** 2026-12-18 16:38:54.318 to 2026-12-19 04:59:32.741 (device log time). An internal schedule record labels its clock as GMT; use that when correlating with other evidence.

> **Privacy:** The raw archive is not committed. It contains device/network identifiers. This report records only sanitized findings.

## Executive assessment

| Area | Assessment |
|---|---|
| `daemon12138` execution | 160 init launch attempts; every observed attempt failed at `execv` with `Permission denied`. No successful daemon execution appears in this log. |
| Restart behavior | Attempts recur at approximately five-second intervals from 04:46:16 to 04:59:32. |
| DNS | Two DNS-over-TLS transactions complete successfully in the captured interval. |
| ADB | `authentication not required` appears. The log does not identify a remote IP or TCP port for this transport. |
| Bugjaeger / scrcpy | Two `app_process` instances invoke `com.genymobile.scrcpy.Server`; `tstsock` connects and package-info processing is logged. This is consistent with the owner's Bugjaeger/scrcpy use, not evidence of GreedyRat. |
| GreedyRat C2 | No external GreedyRat endpoint or attributable C2 session is recorded in this log. Logcat alone cannot rule out network activity. |
| Audit completeness | Kernel audit reports `audit_lost=9735` and `rate limit exceeded`; SELinux/audit event coverage is incomplete. |

## 1. daemon12138 — repeated launch failure

The first recorded init attempt is at **2026-12-19 04:46:16.524** (log line 1250). The last is at **04:59:32.731** (line 7438).

The archive contains **160** `starting service 'daemon12138'` records. The intervals between starts range from **5.003 to 5.014 seconds**, consistent with init's restart loop. Each observed cycle contains:

1. init reports that it is starting `daemon12138`;
2. `cannot execv('/system/bin/daemon12138')` returns **Permission denied**;
3. the attempted service exits with status **127**;
4. init sends signal 9 to the failed service process group and cleans up its cgroup.

Representative records: lines 1250–1253; repeated through lines 7438–7441.

**Interpretation:** this is evidence of repeated *failed exec attempts*, not 160 successful daemon launches. The allocated PIDs in these init messages must not be mistaken for a running daemon process. The result is consistent with the previously documented owner-applied mode `0000`; this log itself does not contain a fresh `stat` result and therefore does not independently establish the file's current mode. The original observed firmware mode remains `0755`; `0000` is the owner's mitigation.

## 2. Network and DNS

- The log records the Wi-Fi interface `wlan0` as up and provides a private LAN interface address. The address is intentionally omitted from this public report.
- At 04:57:19 and 04:57:44, Android's resolver logs `res_tls_send: performing query over TLS`, completes the TLS handshake, receives a response, and records `rcode=0` / `got answer from DoT` (approximately lines 6249–6313 and 6745–6778).
- The resolver output does not disclose the DNS-over-TLS server hostname. These records confirm successful DoT queries at those moments; they do not identify the provider.
- No external IPv4 destination, GreedyRat hostname, MQTT broker, or daemon-attributed socket endpoint is present in this log.

**Limitation:** this is a logcat export, not a packet capture or complete socket telemetry. Absence of an endpoint here does not prove that no encrypted, intermittent, dormant, or earlier connection existed.

## 3. ADB and scrcpy activity

At 04:58:13.877, `adbd` logs an ADB transport (`host-37`) as already offline and states **`authentication not required`** (lines 6927–6930). The daemon then logs repeated failed attempts to connect to local abstract sockets named `sixo_bj_diagnostics` and `tstsock`.

At 04:58:15, two `app_process` PIDs invoke `com.genymobile.scrcpy.Server`. The helper logs show:
- device identification as `Google rk3326_sgo (Android 12)`;
- control enabled and clipboard disabled;
- socket name `tstsock` connecting;
- a package-info exchange and a completed package-processing step.

The `sixo_bj_diagnostics` socket name, the scrcpy server entry point, and the fact that this archive was exported by Bugjaeger make this activity highly consistent with the owner's diagnostic/screen-control session. The log does **not** show a hostile incoming client or identify an outside IP. Do not classify these lines as GreedyRat behavior.

The `authentication not required` entry is still a security concern because it indicates an unauthenticated ADB transport state. This log does not establish whether that transport was reachable beyond the local network, nor does it prove internet exposure.

## 4. Audit and SELinux visibility

The kernel audit counter increases through the captured session:
- `audit_lost=9725` at 04:47:04;
- `audit_lost=9729` at 04:55:54;
- `audit_lost=9734` at 04:55:58;
- `audit_lost=9735` at 04:58:16.

The last record also states `audit_rate_limit=5`, `audit_backlog_limit=64`, followed by `rate limit exceeded`. Consequently, some audit events were dropped and the SELinux/audit picture is not complete.

Visible AVC records include graphics allocator, shell/idmap2, and storage/mount-related accesses marked `permissive=1`. They are not, by themselves, evidence of daemon activity or compromise. This is consistent with the previously observed system-wide SELinux `Permissive` state.

## 5. OEM projector UI activity

The export records the TXBOX system UI opening `ProjectorActivity`, `ProjectorVerticalActivity`, and `Projector4PointActivity`. The large groups of `ProjectUtils`, `changeXY`, and `TaitouService` messages are mostly coordinate/value logging associated with projection geometry and four-point keystone adjustment. They are emitted at Error log level, but the message bodies are largely diagnostic values rather than exception traces.

At 04:56:34, `ProjectorActivity.changeZidongTixing` reports `result==false` and logs a system-process `ContextImpl` service warning. This is a separate OEM UI/service behavior to investigate only if the automatic-reminder setting is malfunctioning; it is not a GreedyRat indicator.

Earlier, `com.bozee.usbdisplay` and later `com.android.tv.settings` are reported with non-touchable alert windows whose alpha is reduced from 1.00 to 0.80. Overlay warnings alone do not establish malicious behavior.

## 6. What this log changes in the case

**Corroborated by this new artifact**
- Init continues attempting to start the daemon at approximately five-second intervals.
- Every daemon launch attempt visible in this export is blocked before execution by `Permission denied`.
- Successful DNS-over-TLS lookups are present.
- The ADB transport reports `authentication not required`.
- Bugjaeger/scrcpy diagnostic activity is visible during the capture.

**Still unknown**
- The current on-disk mode and hash of `/system/bin/daemon12138` at the time of this log.
- Whether the daemon ran at any time outside the captured interval.
- Whether ADB is exposed beyond the LAN.
- The DNS-over-TLS provider/hostname and queried names.
- Whether any earlier or separate network session contacted GreedyRat infrastructure.

## 7. Recommended read-only follow-up

Preserve the current mitigation and backups. Do not execute, chmod, delete, or replace the daemon. For the next live snapshot, correlate the current file metadata, init state, process list, and TCP listeners while preserving the active Bugjaeger connection. Do not infer internet exposure from `authentication not required` alone; establish the listener address, port, and network boundary separately.

---
**Evidence handling:** source log retained in the conversation upload; this sanitized report is the repository record. No binary, APK, MAC address, private IP, token, or Wi-Fi credential is added.
