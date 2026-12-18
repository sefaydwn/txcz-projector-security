# Safety, privacy, and responsible disclosure

## Immediate precautions

If a device contains a suspicious system binary and an init service configured to launch it, treat the device as untrusted while investigating. A practical precaution is to disconnect it from the primary home network or place it on an isolated guest network. Avoid entering account passwords or sensitive credentials on the device until its status is understood.

## Do not make the evidence worse

- Do not execute the suspicious binary.
- Do not change its mode with `chmod`.
- Do not delete the binary or init files before preserving evidence.
- Do not flash generic projector firmware. RK3326 devices can have different boards, memory layouts, display controllers, and Wi-Fi chips.
- Do not assume SELinux can safely be switched from permissive to enforcing without checking the vendor policy and boot behavior.

## Public disclosure rules

This repository documents observations, not accusations. Use cautious language such as "indicator", "observed", and "not established". Do not claim that a manufacturer, vendor, or every device model is malicious based on one sample.

Before publishing:
- Remove serial numbers, MAC addresses, local/public IPs, account identifiers, Wi-Fi names, and tokens.
- Do not upload full proprietary APKs, firmware images, or executable malware.
- Keep original evidence in a private, access-controlled location.
- Record hashes and timestamps so that others can verify the chain of custody.
- Give affected vendors or maintainers a reasonable opportunity to respond before making claims that identify them as responsible.

## Scope disclaimer

This repository is an independent community research project. It is not affiliated with or endorsed by TXCZ, Rockchip, Google, or any threat-intelligence vendor. The findings apply only to the examined sample and device until independently reproduced.
