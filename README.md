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

## Port Status (`SM-F936B`, `v0.1.57-fold4.3` Phone-Booted)

| Area | Status | Observed Behavior |
|---|---|---|
| Boot to SpringBoard / UI | ✅ Works (22–34 fps active) | Reaches interactive **iOS 27.2.1 (`24B91034`, `iPhone19,4` iPhone Duo)** SpringBoard UI (`launchd` +57.4s, `backboardd` +136.9s, `guest ready` +157.0s, `SpringBoard` +174.1s in 513.5 s boot; 21.8–29.4 fps sustained, `p50` 41.9 ms). |
| ARMv9.5 / `arm64e` Emulation | ✅ Much Faster | `arm64e` subtype 12 accepted on 39-bit VA host; `FEAT_PAuth_LR` lowered (`pacibsppc`), `insn::text_fixup_v95` span proving + epilogue/slack lowering + lazy CSSC host patching cut `v95` CSSC traps >20x (`731k–1.76M / 60s` vs `17.52M / 60s`; `0` kernel panics; `1` `hosted cs:` at +385s). |
| Display Output | ✅ Works | `1812x2176` inner panel scanned out via `virtio-gpu` (`226 frames / 10 s` at `8.1–8.8 ms` mean helper copy); cover backlight & portrait fallback fixed. |
| 3D GPU (`kgsl-svm` + Metal) | ✅ Improved (0 ENOMEM) | `NativeAdrenoMetal.bundle` (`iPhone19,4 24B91034`) + `gpuaddon` load and composite SpringBoard; 3 `ENOMEM` retire/destroy races fixed and NEON XXH3 (`page_hash_neon`) + coalesced sync reduced `kgsl-svm` fences to `8.7–13.0 ms` mean (`up 10.1–12.3 ms`, `dl 6.6–7.1 ms`); 2 isolated late GPU page faults cleanly contained/respawned. |
| Dual-Touch & Fold Hinge | ✅ Works | Primary inner touchscreen (`282 frames in 2690 ms` tested live at `+409.6 s`) + read-only `sec_touchscreen2` cover panel remapping + `SW_LID` hinge lift-all. |
| Wi-Fi | 🟡 Partial | AIDL-first + HIDL (`IWifi@1.0..1.5`, `ISupplicant@1.0..1.4`) fallback wired; scan reports running, initial `ISupplicant` probe logs AIDL-absent errors before HIDL path. |
| CPU Topology & Takeover | ✅ Works | Qualcomm `core_ctl` isolation handling + periodic `core_ctl_tick()` affinity refreshes keep all 8 host cores active (`4E + 4P` vCPU split). |
| Return to One UI | ✅ Works | Restores One UI cleanly in place (`Enforcing`, `74 s`) via Volume Up + Volume Down chord / `oneios-tool phone return`. |
| Audio / Camera / Sensors | ⚠️ Partial / Not Ready | Audio output hits `AAUDIO_ERROR_DISCONNECTED`; 0 cameras exposed; motion sensors attached with synthetic reports only; cellular/Face ID not supported. |

---

## Known Issues & Active Work

1. **Occasional Residual GPU Page Faults & `0x201ac0` Traps (`v0.1.57-fold4.3`)**:
   - `v95` lowering/patching and `kgsl-svm` race/hashing fixes eliminated `ENOMEM` errors and cut CSSC traps >20x.
   - Two isolated `kgsl-svm` GPU page faults (`slice 32` / `slice 31`), four late `0x1e266f424` (`0x201ac0`) traps, and one `hosted cs:` hash mismatch (`pid 200` at +385.0 s) remain under investigation across the 513.5 s verification boot.
2. **USB/ADB & Log Extraction**: Use `oneios-tool` release assets on device (`adb` / `su`) to pull `xnuhost.log` and `ioslog` snapshots without third-party Apple artifacts.

---

## Credits & Upstream Projects

- **[akshaynexus/OneiOS](https://github.com/akshaynexus/OneiOS)** — Upstream OneiOS runtime, XNU hosted patches, prelink pipeline, and GPU bridge.
- **[fahadalijaved/OneOS](https://github.com/fahadalijaved/OneOS)** — Upstream OneOS dual-boot switcher app ([`jinkun1998/OneOS`](https://github.com/jinkun1998/OneOS) Fold4 fork).
- **License:** jinkun1998's Galaxy Z Fold4 port files, configurations, and additions in this repository are **Copyright (c) 2026 jinkun1998 — All Rights Reserved** ([LICENSE](LICENSE); written permission required). Upstream open-source components (Apple XNU APSL 2.0, UniXNU / Droid-VM BSD-2-Clause-Patent, `akshaynexus/OneiOS` MIT, Mesa Turnip MIT, `metal2vulkan` / `metal2vulkan-rt` GPL-2.0-or-later / LGPL-3.0-or-later, NativeMetal / NativeAdreno / AdrenoPM4 MIT) remain under their own licenses as listed in [NOTICE](NOTICE).
