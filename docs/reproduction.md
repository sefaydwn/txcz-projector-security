# Read-only reproduction guide

This guide is for owners who want to check whether their device contains the same indicators. Commands are intended for inspection only. Do not change file permissions, execute the binary, remove files, or edit init configuration during evidence collection.

## 1. Record basic properties

```sh
getprop ro.txcz.model
getprop ro.product.board
getprop ro.product.model
getprop ro.build.version.release
getprop ro.build.fingerprint
getprop ro.build.type
getenforce
```

Redact serial numbers, MAC addresses, Wi-Fi names, public IPs, and account identifiers before sharing output.

## 2. Inspect the daemon file without executing it

```sh
ls -lZ /system/bin/daemon12138
stat /system/bin/daemon12138
sha256sum /system/bin/daemon12138
md5sum /system/bin/daemon12138
```

Compare hashes, not filenames. Never use `chmod` to make the file executable.

## 3. Inspect init configuration and service state

```sh
grep -n -A8 -B3 daemon12138 /system/etc/init/vendor.daemon12138.rc /vendor/etc/init/hw/init.rk30board.rc
getprop persist.daemon12138_switch
getprop init.svc.daemon12138
```

If collecting logs, preserve the timestamp and include only relevant init messages. Remove identifiers and unrelated private log entries.

## 4. Identify TXBOX package metadata

```sh
dumpsys package com.shzhtxcz.txbox
pm path com.shzhtxcz.txbox
```

Use the returned APK path to inspect package metadata. Do not publish the APK itself unless you have permission to redistribute it.

## 5. Extract selected static strings

Replace the APK path below with the exact path returned by `pm path`:

```sh
unzip -p /path/to/base.apk classes.dex | strings | grep -iE 'register|task|upload|install|uninstall|shell|exec|command|heartbeat|http://|https://'
```

A matching string is not proof that the associated behavior is executed. Follow up with decompilation and code-path analysis before making behavioral claims.

## 6. Share a safe report

Include:
- Device SoC/board and Android version.
- Firmware fingerprint with unique identifiers redacted.
- File size, mode, SELinux label, and cryptographic hashes.
- Exact init configuration lines and relevant timestamped error messages.
- Package name/version and sanitized static indicators.
- Collection date and the commands used.

Do not share:
- Serial number, MAC address, Wi-Fi credentials, local/public IP, Google account details.
- Full logcat dumps, private tokens, certificates, or personal files.
- Proprietary firmware or APKs without redistribution rights.
- Executable malware samples.
