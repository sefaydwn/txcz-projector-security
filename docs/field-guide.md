# TXCZ Projector / daemon12138 — Field Guide

**Case date:** 18 December 2026  
**Scope:** One RK3326 / Android 12 projector using TXCZ firmware.  
**Purpose:** A concise companion to the illustrated PDF casebook.

## Executive finding

The examined `/system/bin/daemon12138` sample has MD5 `6bbc6e975670a6505fa0eeac25ecc592`, which appears in QiAnXin XLab's GreedyRat sample IOC list. XLab explicitly includes HY320 projectors running TXCZ firmware in its affected-device discussion. This is a strong sample/family and device-class match, not proof that this particular projector successfully joined the botnet.

## Device and sample

- SoC / OS: Rockchip RK3326 / Android 12.
- Firmware properties: `rk3326_sgo`, `rk3326-V12_PaoTong-daemon12138`, board `rk30sdk`.
- Binary: `/system/bin/daemon12138`, 10,763,632 bytes.
- SHA-256: `af1ecf8fc1bf25ad10763c866233e539f907ad3d7218caeddf52a7a340d896fc`.
- MD5: `6bbc6e975670a6505fa0eeac25ecc592`.
- Go 1.19.10, Android/ARM, GOARM=7; channel `huang15T_v2`, build version `1164`, build time `2025-10-21 06:21:41`.

## Static capabilities found

The binary contains Go symbols and strings for MQTT command handling (`message_handler_cmd`, `RunShApp`, `RunHideSh`), APK install/uninstall, HTTP/SOCKS5 proxy, heartbeat, QEMU/Redroid cloud-phone orchestration, download/staging paths, and Chromium DevTools automation. These show compiled capabilities, not successful execution.

## Init and owner intervention

The firmware init service references `/system/bin/daemon12138` and starts it after boot completion. A vendor property trigger also starts/stops it using `persist.daemon12138_switch`.

**Critical provenance correction:** the owner states that mode `000` was deliberately applied during previous remediation with another AI assistant, and some files were deleted. The current `----------` permission is therefore a post-intervention mitigation, not an original firmware default.

Latest supplied output:
- Mode `000`; service state `restarting`; switch `0`.
- No process in `ps`.
- Init logs repeatedly show `Permission denied`, exit status 127, and retry attempts at about five-second intervals.

Conclusion: at the time of this post-intervention check, init is trying and failing to execute the binary. This is not proof of current daemon execution or C2 activity.

## External cross-case research

1. QiAnXin XLab's 30 November 2026 GreedyRat report lists HY320 projectors with TXCZ firmware and includes the exact MD5 above. It describes MQTT command-and-control, proxyjacking, monetization SDKs, DDoS/ADB/task commands, and QEMU/Docker cloud phones. Campaign-wide counts must not be attributed to this one device.
2. XLab reports an A95X F3 Air firmware package containing a `daemon12138` sample, but says it could not reproduce the route or determine whether the vendor update server was compromised or the vendor was involved.
3. BruBread/Hy300-Root's public owner notes report the same SHA-256, init service, and `/data/adb/prebuilt` path on a separate device. Its observations are useful corroboration but remain a separate case; its author labels the dropper theory unproven.

## Confidence matrix

| Claim | Assessment |
|---|---|
| Exact sample appears in GreedyRat IOC list | High |
| TXCZ/HY320 class is in XLab's affected-device list | High |
| Firmware init config attempts daemon startup | High |
| Daemon successfully ran on this device | Not established |
| This device contacted C2 | Not established |
| This device routed proxy traffic | Not established |
| Firmware vendor intentionally planted it | Not established |

## Safe next steps

- Record that `0755` was the initial observed mode and `0000` was deliberately applied later by the owner as a mitigation. Do not change the current permission state during evidence collection.
- Keep the projector off sensitive networks while investigating.
- Reconstruct the prior remediation log: exact deleted paths, property changes, permission changes, and dates.
- Inventory remaining init scripts, packages, OTA components, and `/data/adb` paths read-only.
- Obtain a model/board-matched, verifiable clean firmware image before considering reflashing.
- Do not treat factory reset alone as proof of firmware cleanliness.

## Sources

- QiAnXin XLab: https://blog.xlab.qianxin.com/greedyrat-turns-android-tv-boxes-into-a-money-printing-cloud-phone-farm-proxyjacking-empire/
- The Hacker News: https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html
- BruBread/Hy300-Root: https://opencode.terrychan.org/BruBread/Hy300-Root/blob/main/MALWARE_FINDINGS.md
- eSecurity Planet: https://www.esecurityplanet.com/malware/news-tzrat-android-malware-screen-streaming/
