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
