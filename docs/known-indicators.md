# Known indicators and sample notes

This file records strings extracted from the previously collected `daemon12138` sample and context from external family reporting. These are investigation leads, not a blocklist and not proof of live communication from the examined projector.

## Exact sample identity

- SHA-256: `af1ecf8fc1bf25ad10763c866233e539f907ad3d7218caeddf52a7a340d896fc`
- MD5: `6bbc6e975670a6505fa0eeac25ecc592`
- Build metadata: Go 1.19.10, Android/ARM, GOARM=7, channel `huang15T_v2`, version `1164`, build time `2025.10.21.06.21.41`.

## Strings extracted from the sample

- `dhcp.pansy.pw:443`
- `https://ipfly.supbox.xyz`
- `https://api.aibigdatausa.com/onlinedo/api/heartbeat`
- `https://cp.ketts.online/cloudPhone/pub/resendMsg`
- `https://oss.aibigdatausa.com/runapk/service.apk`
- `https://sh.aibigdatausa.com/redroid_2025_05_16.tar`
- ZeroTier network ID: `4afed48f95b93266`
- Monetization/proxy SDK names: `pawns`, `repocket`, `honeygain`, `earnfm`, `bitping`, `onlinesdk`
- File/path strings: `/data/adb/prebuilt/main`, `/data/adb/prebuilt/binary`, `/data/local/tmp/app.apk`, `/data/local/tmp/tmp.apk`
- Remote task/shell handler strings: `RunShApp`, `RunHideSh`, `message_handler_cmd`, `message_handler_install`, `message_handler_port_reverse_transfer`
- Cloud-phone operation strings: `startCloudPhone`, `stopCloudPhone`, `runCloudPhone`, `dropCloudPhone`.

## Family-level reporting context

A public threat-intelligence report dated 2026-11-30 described a GreedyRat campaign involving Android TV boxes, proxyjacking, cloud-phone infrastructure, and remote tasking. It discussed MQTT C2 infrastructure including `38.46.222.130:1884` and topics `devices/all` and `devices/<device ID>`.

**Important limitation:** this report discusses multiple builds/samples. The exact v1164 binary on the examined projector should not automatically be assigned every capability or infrastructure item from later/different samples. No live connection to the listed infrastructure has been confirmed on this device.

## Use in future analysis

- Search DNS, firewall, and network logs only in an isolated environment and only where lawful.
- Do not connect to, probe, publish credentials to, or attempt to control any listed infrastructure.
- Do not treat an IOC as proof without timestamped device-side evidence.
- Record the source and date for any newly confirmed indicator.
