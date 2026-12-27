# No-flash live cleanup — best-effort procedure

Date: 2026-12-27  
Target: TXCZ / RK3326 / Android 12 projector, model property previously observed as rk3326_sgo.

## Purpose

This procedure is for owners who do not want to flash firmware. It documents reversible containment and carefully staged cleanup while Android is running. It is **not** a guarantee of complete eradication: a privileged component in /system and its init service definitions may remain, and a factory reset may restore or re-enable vendor components depending on the device's reset implementation.

The known daemon binary was already observed with mode 0000, an owner-applied mitigation. That blocks execution but does not remove the binary or init definitions.

## Safety rules

- Disconnect Wi-Fi / Ethernet before cleanup and keep the projector off sensitive networks.
- Preserve hashes, logs, APKs, and init configuration as evidence before changing them.
- Do not execute the daemon, chmod it executable, or delete arbitrary files from /system, /vendor, /product, /odm, or /data.
- Do not disable TXCZ or other vendor packages until checking whether they provide the launcher, settings, input, projection, or remote-control functions needed by the device.
- Do not remove `com.aispeech.tvui`, `com.bozee.usbdisplay`, or `com.rockchip.itvbox` merely because TXCZ is recorded as their installer. Installer attribution does not prove maliciousness or dependency.
- Keep a way to re-enable any package disabled during testing.

## Stage 1 — immediate reversible containment

Run as root:

```sh
su
echo "=== daemon state before ==="
getprop init.svc.daemon12138
getprop persist.daemon12138_switch
stat /system/bin/daemon12138 2>&1

echo "=== request service stop ==="
setprop persist.daemon12138_switch 0
stop daemon12138
sleep 2

echo "=== daemon state after ==="
getprop init.svc.daemon12138
getprop persist.daemon12138_switch
ps -A | grep -i daemon12138
ls -ld /proc/$(getprop init.svc_debug_pid.daemon12138) 2>&1
```

Expected: switch property is 0; daemon service is not running; daemon file remains mode 0000. The debug PID property may be stale, so verify with `ps` and `/proc`; do not treat the property alone as proof of a live process.

If the service immediately returns to a start loop, do not start changing init files blindly. Capture the service state and logs first. The boot-completed init trigger may be separate from the vendor property trigger.

## Stage 2 — inventory before disabling TXCZ

Run read-only checks and save their output:

```sh
su
echo "=== package paths and enabled state ==="
pm path com.shzhtxcz.txbox
pm list packages -d | grep -E 'txbox|aispeech|bozee|rockchip'
dumpsys package com.shzhtxcz.txbox | grep -iE 'versionName|versionCode|enabled=|User 0|stopped=|enabledComponents|disabledComponents'
echo "=== launcher candidates ==="
cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
echo "=== TXCZ components ==="
dumpsys package com.shzhtxcz.txbox | grep -iE 'Activity|Service|Receiver|Provider|TaitouService'
echo "=== daemon init references ==="
grep -R -n 'daemon12138' /system/etc/init /vendor/etc/init /product/etc/init /odm/etc/init 2>/dev/null
```

Do not disable the TXCZ package until it is clear whether it owns the HOME launcher or essential settings/input services. Earlier evidence showed a TXCZ service in `com.android.tv.settings`; that dependency must be assessed before disabling the package.

## Stage 3 — optional reversible TXCZ disable test

Only after confirming that TXCZ is not the active HOME launcher and does not provide essential device controls, the owner may choose a reversible user-0 disable test:

```sh
su
pm disable-user --user 0 com.shzhtxcz.txbox
pm list packages -d | grep com.shzhtxcz.txbox
```

If the launcher, settings, remote, projection, or input behavior breaks, restore immediately:

```sh
su
pm enable com.shzhtxcz.txbox
```

This disables the package for Android user 0; it does not remove its system APK from the read-only system image and does not prove that all related components are gone.

## Stage 4 — data cleanup (only after package dependency review)

Do not recursively delete guessed directories. First inspect package-owned data paths and any package-specific files. Preserve evidence before removal. A package data clear can erase settings and local state, and may not remove system-level code or init services.

If the owner elects to clear TXCZ app data after confirming the impact, the Android package manager operation is:

```sh
su
pm clear com.shzhtxcz.txbox
```

This is destructive to that app's local data and is not a malware eradication guarantee. Do not run it until the owner has decided that losing the app's local settings/data is acceptable.

## Stage 5 — after every factory reset

A factory reset may clear user data but may not replace the system/vendor partitions. Repeat the following checks after each reset:

- Verify `/system/bin/daemon12138` exists or not, and record its mode, size, and SHA-256.
- Verify `persist.daemon12138_switch` and `init.svc.daemon12138`.
- Search init directories for daemon service definitions.
- Check whether TXCZ is enabled and whether its package version changed.
- Reapply reversible containment only after confirming current state.
- Keep the device disconnected from sensitive networks until checks pass.

Do not assume a reset removed the daemon. If reset restores the daemon or its init rules, the no-flash cleanup is only a temporary mitigation.

## Current case-specific facts

- `/system/bin/daemon12138` was observed at 10,763,632 bytes, owner root:group shell, SELinux label `u:object_r:system_file:s0`, mode 0000.
- `persist.daemon12138_switch` was observed as 0 while `init.svc.daemon12138` reported restarting in earlier snapshots.
- `/system/etc/init/vendor.daemon12138.rc` defines the native service and starts it on `sys.boot_completed=1`.
- `/vendor/etc/init/hw/init.rk30board.rc` separately starts/stops it according to `persist.daemon12138_switch`.
- TXCZ package `com.shzhtxcz.txbox` has shell/install-related class references. Its exact operational role and dependencies must be checked before disabling it.
- TXCZ was recorded as installer for `com.aispeech.tvui`, `com.bozee.usbdisplay`, and `com.rockchip.itvbox`; this does not by itself justify removing those packages.

## Completion criteria

Record the device as **contained / best-effort cleaned**, not fully clean, unless all relevant persistence locations and runtime behavior have been checked. Since the known daemon and init definitions reside in system/vendor areas, no-flash cleanup cannot guarantee removal from the firmware image. A reset can undo user-data-level changes or restore vendor defaults.

Status: procedure documented; device cleanup has not yet been performed by this document.

## Live execution result — 2026-12-27

The owner ran Stage 1 from a root shell and supplied the terminal output. Observed results:

- Before the stop request, `init.svc.daemon12138` was `restarting`; `persist.daemon12138_switch` was already `0`.
- `/system/bin/daemon12138` remained present at 10,763,632 bytes with mode `0000`, owner `root:shell`, and the previously recorded timestamps.
- After `setprop persist.daemon12138_switch 0`, `stop daemon12138`, and a two-second wait, `init.svc.daemon12138` reported `stopped`.
- The switch property remained `0`.
- `ps -A | grep -i daemon12138` returned no matching process.
- `init.svc_debug_pid.daemon12138` was empty in the post-stop check.

Interpretation: the native init service was successfully stopped at the time of the check, and no daemon process was visible. The binary and init definitions remain; this is runtime containment, not eradication. The next required step is the read-only Stage 2 inventory before considering any TXCZ package changes.

## Stage 2 inventory result — 2026-12-27

The owner ran the read-only Stage 2 checks and supplied the output. Observed:

- Updated TXCZ package path: `/data/app/~~rpRLy4HZ9Ud-CIEyHcxIHw==/com.shzhtxcz.txbox-TdfMUunVbMT-4evNxHEAeg==/base.apk`.
- Updated package version: `6.26.0816.rk7pro`, versionCode `546`. The factory package record is version `3.8.1014.rk7pro`, versionCode `537`.
- The updated package's user-0 state reports `enabled=3`; `pm list packages -d` also lists `com.shzhtxcz.txbox`. On this Android package-manager output, this indicates the package is already disabled for user 0. Do not issue another disable command as if it were currently enabled.
- The current HOME resolver points to `com.spocky.projengmenu/.ui.home.MainActivity`, not TXCZ.
- The TXCZ package dump lists receivers for online/offline, USB, install/uninstall results and a TX broadcast action, plus service resolver entries for `RegisterService`, `LogService`, and `MessengerUtils$ServerService`. Resolver/manifest registration is not proof that these services are currently running.
- The disabled-package listing also includes `com.aispeech.tvui`, `com.shzhtxcz.txbox.launcher`, and `com.rockchip.itvbox`; this output alone does not establish why they were disabled or whether they are safe to remove.
- The daemon remains `stopped`, the switch property remains `0`, and the process filter returned no matching daemon/TXCZ/Redroid/QEMU/ZeroTier processes at the time of the check.
- The init references remain: `/system/etc/init/vendor.daemon12138.rc` defines the service and a boot-completed start action; `/vendor/etc/init/hw/init.rk30board.rc` contains the property-based start/stop actions at lines 277–280.

Interpretation and next step: runtime daemon containment is confirmed for this snapshot; TXCZ is already disabled for user 0 and is not the current HOME launcher. Do not clear its data or remove related packages yet. The prior observation of `com.shzhtxcz.txbox.service.TaitouService` hosted under `com.android.tv.settings` remains a separate dependency question; the current grep of TXCZ's own package dump does not resolve it. The persistent init definitions remain the main unresolved autostart path. Further changes should wait until the boot trigger and TV settings service dependency are checked.


## Stage 3 read-only findings — boot trigger and TV settings — 2026-12-27

The owner supplied output from the follow-up checks:

- `sys.boot_completed=1`, `persist.daemon12138_switch=0`, and `init.svc.daemon12138=stopped` at the time of inspection.
- `/system/etc/init/vendor.daemon12138.rc` contains:
  ```
  service daemon12138 /system/bin/daemon12138
      user root
      group root
      seclabel u:r:su:s0

  on property:sys.boot_completed=1
      start daemon12138
  ```
- `/vendor/etc/init/hw/init.rk30board.rc` contains the separate property actions:
  ```
  on property:persist.daemon12138_switch=1
      start daemon12138
  on property:persist.daemon12138_switch=0
      stop daemon12138
  ```
- This confirms two distinct init actions: a boot-completed start action and a property-controlled start/stop action. The snapshot currently shows the service stopped, but it does not prove the boot-completed action is harmless on the next boot. The ordering/timing of the two actions and the effect of the current mode-0000 binary must not be inferred solely from these file excerpts.
- The runtime service table shows `com.android.tv.settings/com.shzhtxcz.txbox.service.TaitouService` as a started service in process `com.android.tv.settings`, PID 919, with APK `/system/app/TxczSetting/TxczSetting.apk`, `startRequested=true`, and a boot-completed allow-list reason. This is evidence that the service is active in the TV Settings process.
- The earlier package-dump grep against `com.android.tv.settings` did not return a matching declaration. The runtime ServiceRecord is stronger evidence of activity than the package grep, but the output does not establish what the service does or whether it is required for projector controls.
- No init files were edited. No package was newly disabled, no package data was cleared, and no files were deleted in this stage.

Interpretation: retain the current runtime containment. Do not edit the init definitions or disable `com.android.tv.settings` / TXCZ-related system components until their implementation and device-control dependencies are understood. Next checks should inspect the TxczSetting APK/package metadata and service-specific runtime details, while continuing to monitor `init.svc.daemon12138` and the daemon process list. A reboot test is not recommended until the user understands that the boot-completed init rule may attempt to start the daemon again.


---

## Final status update — 2026-12-27 (supersedes earlier next-step wording)

The owner reports that the projector has been restarted multiple times since the daemon execution block was applied and that `daemon12138` has not been able to run. The last captured live checks showed:

- `persist.daemon12138_switch=0`
- `init.svc.daemon12138=stopped`
- no `daemon12138` process in the process list
- the daemon binary still present with mode `0000`
- the init service definitions still present

This should be described as **best-effort runtime containment**, not complete removal from firmware.

The TXCZ user package `com.shzhtxcz.txbox` was already disabled for user 0 in the captured state. The separate `com.android.tv.settings` package and its active `TaitouService` were deliberately left running. The projector's vendor settings interface and Android settings interface must both be preserved.

### Warning about optional sections above

The earlier Stage 3 (disabling TXCZ) and Stage 4 (clearing TXCZ data) sections are historical technical notes, **not recommendations from this project**. They were not part of the final safe-stop work and should not be followed as general HY300 instructions. Disabling vendor settings or clearing its data can break the projector's settings, launcher, remote-control, projection, input, or update functions. The project does not recommend those actions.

Likewise, editing init files, deleting system/vendor files, bind-mounting over firmware components, changing SELinux policy, or flashing an unverified image are not recommended. Such changes require exact-board knowledge and a verified recovery route and remain the responsibility of an owner who independently chooses to proceed.

See [Solution and risk notice](solution-and-risk-notice-2026-12-27.md) for the final case status and full safety boundary.
