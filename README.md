# OneiOS-fold4

Port tracking, documentation, device manifest, and public runtime releases for running **iOS 27.2.1** (`24B91034`, `iPhone19,4` / iPhone Duo) side-by-side with One UI on a rooted **Samsung Galaxy Z Fold4** (`SM-F936B`, `q4q`, Qualcomm `SM8475` / Adreno 730, KernelSU).

This companion repository hosts the **Galaxy Z Fold4** tracking status, changelog, `devices.json`, and **PAT-free public GitHub Releases** required by the [OneOS](https://github.com/jinkun1998/OneOS/tree/feature/fold4-oneios-support) Android switcher app. Nothing is flashed: Android's kernel keeps running, OneiOS runs source-built XNU (`xnu-12377.121.6`) as a host process (`xnuhost`), and **no Apple files** are ever hosted in this repository or its releases.

[![Latest Release](https://img.shields.io/github/v/release/jinkun1998/OneiOS-fold4?label=Runtime%20Release&style=flat-square&logo=github&color=brightgreen)](https://github.com/jinkun1998/OneiOS-fold4/releases/latest)
![Device](https://img.shields.io/badge/Device-Galaxy%20Z%20Fold4%20%7C%20SM8475-555555?style=flat-square)
![iOS Target](https://img.shields.io/badge/iOS-27.2.1%20(24B91034%20%7C%20iPhone19%2C4)-007AFF?style=flat-square&logo=apple&logoColor=white)
![GPU](https://img.shields.io/badge/GPU-Adreno%20730%20%7C%20KGSL--SVM%20%2B%20metal2vulkan--rt-blue?style=flat-square)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=flat-square)](LICENSE)

---

## Hardware & Guest Target

| Item | Detail |
|---|---|
| Host Device | Samsung Galaxy Z Fold4 (`SM-F936B`, board `q4q`, platform `taro`, SoC `SM8475` 8 cores: 4E + 3P + 1 Prime, 39-bit VA) |
| Host GPU | Qualcomm Adreno 730 via `/dev/kgsl-3d0` (`kgsl-svm` + `metal2vulkan-rt` + Mesa Turnip) |
| Guest Target | iOS 27.2.1 build `24B91034` (`iPhone19,4` / `V68AP` — iPhone Duo profile) |
| XNU Kernel | Source-built `xnu-12377.121.6-ios-27.2.1-24B91034-bdb45175b5ca` (`arm64`) |
| Android Companion App | [`jinkun1998/OneOS`](https://github.com/jinkun1998/OneOS/tree/feature/fold4-oneios-support) (`feature/fold4-oneios-support`) |

---

## How OneOS → OneiOS → iOS Works on Galaxy Z Fold4

Switching a rooted Galaxy Z Fold4 into iOS requires **no bootloader/kernel flashing**: One UI's Linux kernel keeps running, while **OneOS** temporarily stops One UI's Android framework (`zygote`, `system_server`) and leaves Samsung's Project Treble vendor HALs active. **OneiOS (`xnuhost`)** then runs a source-built Apple XNU kernel inside a Linux process on top of that kernel, and launches each iOS 27.2.1 process as a Linux child task whose system calls and faults are caught by a tiny bare-metal `stub` and routed back into XNU.

```text
+-----------------------------------------------------------------------+
|  [Layer 6]  iOS 27.2.1 Userland (iPhone19,4 / iPhone Duo, 24B91034)   |
|             launchd, backboardd, SpringBoard (1878x2256@3x,           |
|             FloatingDock, split status bar) + NativeAdrenoMetal       |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  [Layer 5]  Hosted XNU Kernel (kernel.kc: xnu-12377.121.6 + kexts)    |
|             Runs at 0x2000000000 (39-bit VA) with virtio GPU,         |
|             display, HID touch/buttons, block, net & software AES     |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  [Layer 4]  OneiOS Runtime (xnuhost + stub + oneios-display, Rust)    |
|             8 vCPUs (4E+4P core_ctl), ARMv9.5/CSSC lowering,          |
|             kgsl-svm GPU bridge, inner/cover display & dual-touch     |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  [Layer 3]  OneOS Switcher (jinkun1998/OneOS APK + KernelSU Root)     |
|             Stops One UI framework, launches xnuhost, and arms        |
|             Vol Up + Vol Down chord to return to One UI in place      |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  [Layer 2]  Unchanged One UI Linux Kernel + Treble Vendor HALs        |
|             Zero flashing; keeps SurfaceFlinger, /dev/kgsl-3d0,       |
|             evdev (no side-key grab), Wi-Fi HAL & core_ctl live       |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  [Layer 1]  Samsung Galaxy Z Fold4 Hardware (SM-F936B / q4q)          |
|             SM8475 (Snapdragon 8+ Gen 1), Adreno 730 (FD725),         |
|             1812x2176@120Hz inner + cover panels, dual touch, hinge   |
+-----------------------------------------------------------------------+
```

---

## Port Status & Roadmap (`SM-F936B`)

Ordered from **Works** → **Partial** → **Not Ready** to track what is already fixed on hardware, what is actively being worked on for the next release (`v0.1.57-fold4.4`, building on `v0.1.57-fold4.3`), and what remains for future milestones.

### ✅ Works — Fixed & Phone-Verified

| Area | Status | Verified Details |
|---|---|---|
| Boot & iPhone Duo UI | ✅ Works | Boots **iOS 27.2.1 (`24B91034`, `iPhone19,4` / iPhone Duo)** to LockScreen & SpringBoard (`1878x2256@3x`, split status bar `STUIStatusBarVisualProvider_AxisAlignableSplit1878`, `FloatingDock`). Boot time improved from `157.0 s` (`v0.1.57-fold4.3`) to `104.2 s` (`guest ready` / first frame) in pre-`fold4.4` phone verification. |
| 3D GPU (`kgsl-svm` + Metal + Turnip) | ✅ Works | `NativeAdrenoMetal.bundle` (`iPhone19,4 24B91034`) + `metal2vulkan-rt` + Mesa Turnip (`FD725` / Adreno 730) composite SpringBoard with `0` `ENOMEM` (`v0.1.57-fold4.3`). Pre-`fold4.4` Turnip `A725` `SP_XS` base-clearing + `kgsl-svm` overlap fixes eliminated `UCHE: BR_SP` GPU page faults and glitched icons (`0` GPU page faults, `0` `backboardd` respawns, `SpringBoard` `drawn 6 / zero 0 / flat 0`). |
| Display Output (Inner & Cover) | ✅ Works | `1812x2176` inner panel scanned out via `virtio-gpu` (`8.1–8.8 ms` mean helper copy); cover backlight and portrait fallback fixed. |
| Dual-Touch & Fold Hinge | ✅ Works | Primary inner touchscreen + read-only `sec_touchscreen2` cover panel remapping + `SW_LID` hinge lift-all verified live on device. |
| Code-Signing & Guest Stability | ✅ Works | Shadow copy-on-patch execution in pre-`fold4.4` phone verification eliminated `hosted cs:` hash mismatches (`0`), `Text page corruption` (`0`), kernel panics (`0`), and unexpected guest exits (`0`). |
| CPU Topology & Takeover | ✅ Works | Qualcomm `core_ctl` isolation handling + periodic `core_ctl_tick()` affinity refreshes keep all 8 `SM8475` cores active (`4E + 4P` vCPU split). |
| Return to One UI | ✅ Works | Restores One UI cleanly in place (`Enforcing`, `~74 s`) via Volume Up + Volume Down chord or `oneios-tool phone return`. |

### 🟡 Partial — Current Work (In Progress)

| Area | Status | Current State & Active Fix |
|---|---|---|
| Performance & `ARMv9.5` / `FEAT_CSSC` Lowering | 🟡 Partial | `arm64e` subtype 12, `FEAT_PAuth_LR`, and lazy `FEAT_CSSC` lowering cut CSSC traps >20x vs early boots, and pre-`fold4.4` shadow-page fixes halved `vm_fault`s and dropped `ioslog` crashes (`101 → 19`). **In progress:** cutting remaining `>128 MiB` DSC CSSC traps (`1.1–2.9M / 60 s`) and `task::map` lock contention causing LockScreen→HomeScreen swipe lag (8-byte relay stubs + `RwLock` fast path currently under live phone verification for `v0.1.57-fold4.4`). |
| Wi-Fi | 🟡 Partial | AIDL-first + HIDL (`IWifi@1.0..1.5`, `ISupplicant@1.0..1.4`) fallback wired and scans run; initial `ISupplicant` AIDL-absent error logging and end-to-end join reliability still need polish. |
| Motion Sensors | 🟡 Partial | Sensor bridge attaches with synthetic reports only; real host accelerometer/gyroscope feed is not wired yet. |

### ❌ Not Ready — Future Roadmap (To Fix)

| Area | Status | Planned Work |
|---|---|---|
| Audio Output | ❌ Not Ready | Host audio bridge hits `AAUDIO_ERROR_DISCONNECTED`; needs Fold4 AAudio / audio routing fix. |
| Camera | ❌ Not Ready | `0` cameras exposed to iOS; host camera HAL bridge not yet implemented for Fold4. |
| Cellular / SIM / Telephony | ❌ Not Ready | No modem or SIM passthrough (Wi-Fi-only guest). |
| Face ID / Biometrics | ❌ Not Ready | No TrueDepth hardware or biometric bridge; out of scope for now. |

> **Diagnostics note:** Use `oneios-tool` release assets on device (`adb` / `su`) to pull `xnuhost.log` and `ioslog` snapshots without third-party Apple artifacts.

---

## Credits & Upstream Projects

- **[akshaynexus/OneiOS](https://github.com/akshaynexus/OneiOS)** — Upstream OneiOS runtime, XNU hosted patches, prelink pipeline, and GPU bridge.
- **[fahadalijaved/OneOS](https://github.com/fahadalijaved/OneOS)** — Upstream OneOS dual-boot switcher app ([`jinkun1998/OneOS`](https://github.com/jinkun1998/OneOS) Fold4 fork).
- **License:** jinkun1998's Galaxy Z Fold4 port files, configurations, and additions in this repository are **Copyright (c) 2026 jinkun1998 — All Rights Reserved** ([LICENSE](LICENSE); written permission required). Upstream open-source components (Apple XNU APSL 2.0, UniXNU / Droid-VM BSD-2-Clause-Patent, `akshaynexus/OneiOS` MIT, Mesa Turnip MIT, `metal2vulkan` / `metal2vulkan-rt` GPL-2.0-or-later / LGPL-3.0-or-later, NativeMetal / NativeAdreno / AdrenoPM4 MIT) remain under their own licenses as listed in [NOTICE](NOTICE).
