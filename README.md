# OneiOS-fold4

> **Status: Development stopped / archived (2026-12-25).** Active development on this Galaxy Z Fold4 port has ended. The full source repository is now public under the **MIT License** at [`jinkun1998/OneiOS`](https://github.com/jinkun1998/OneiOS) so others can freely use, modify, and build on it.

This companion repository hosts the **Galaxy Z Fold4** tracking status, changelog, `devices.json`, and **PAT-free public GitHub Releases** for the OneOS Android switcher app. Nothing is flashed: Android's kernel keeps running, OneiOS runs source-built XNU (`xnu-12377.121.6`) as a host process (`xnuhost`), and **no Apple files** are ever hosted in this repository or its releases.

[![Latest Release](https://img.shields.io/github/v/release/jinkun1998/OneiOS-fold4?label=Final%20Release&style=flat-square&logo=github&color=brightgreen)](https://github.com/jinkun1998/OneiOS-fold4/releases/latest)
![Status](https://img.shields.io/badge/Status-Archived%20%2F%20Stopped-orange?style=flat-square)
![Device](https://img.shields.io/badge/Device-Galaxy%20Z%20Fold4%20%7C%20SM8475-555555?style=flat-square)
![iOS Target](https://img.shields.io/badge/iOS-27.2.1%20(24B91034%20%7C%20iPhone19%2C4)-007AFF?style=flat-square&logo=apple&logoColor=white)
![GPU](https://img.shields.io/badge/GPU-Adreno%20730%20%7C%20KGSL--SVM%20%2B%20metal2vulkan--rt-blue?style=flat-square)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## Final Progress (as of [`jinkun1998/OneiOS@e35ac5eb`](https://github.com/jinkun1998/OneiOS/commit/e35ac5eb), 2026-12-24)

Work completed after the 2026-12-06 milestone before development stopped:

- **Dual-display & hinge plumbing (`duo-dual-display=1`, `oneios-hinge=1`, `oneios-duo-iomfb-meta=1`)** *(phone-booted on `SM-F936B`)*:
  - [`e35ac5eb`](https://github.com/jinkun1998/OneiOS/commit/e35ac5eb) — Allocated a dedicated 8.21 MiB contiguous RAM-backed `IOBufferMemoryDescriptor` for secondary `display1` (`1338x1608@2x`), fixing the `virtio-display` 100% CPU `vm_fault` loop (`kernel entries made again unchanged 0`, `56,196` swaps accepted/transferred, `4` blank swaps retired, `10.5 ms` frame interval). Guarded `droidvm_virtio_gpu_boot_dirty()` so `display1` blank/CPU-copy frames do not dirty `display0`, named `display0-wl` / `display1-wl` / `virtio-display`, and added `0139-kernel-task-lr.patch`.
  - [`6f983348`](https://github.com/jinkun1998/OneiOS/commit/6f983348) — Removed the 500 ms `DUAL_SCANOUT_STALE_NS` fallback in `should_present_dual_scanout` so dual scanout stays on the preferred display once flushed instead of thrashing.
  - [`5301a93e`](https://github.com/jinkun1998/OneiOS/commit/5301a93e) — Materialized `last_direct_frame` into `Snapshot` once on idle `End::Hinge` so unfold/fold-back stays lit under `display-present=ahb` *(phone-booted + 64/64 `oneios-display` unit tests)*.
  - [`14e6e03f`](https://github.com/jinkun1998/OneiOS/commit/14e6e03f) — Made `offeredToVirtioDisplay` and `activeResourceFor` per-display/per-scanout with round-robin dequeue and unlocked `transferred` on forced `retireSwap` failure.
  - [`e2555f10`](https://github.com/jinkun1998/OneiOS/commit/e2555f10)..[`3b515319`](https://github.com/jinkun1998/OneiOS/commit/3b515319) — CoreMotion / `locationd` hinge-angle replay and `ONEIOS DEVSTATE` (`0xff0c/0x22`) HID support.
- **Open items when development stopped**:
  - **Cover screen touch** does not work under `duo-dual-display=1` (zero touch gesture lines recorded in the final log).
  - **Live cover ↔ inner layout switching** (`SpringBoard` `DCMResolved` / live scanout switch) stays on the cover layout across fold/unfold, even though `xnuhost` receives both `unfolded` and `folded` hinge events.
  - **Camera, cellular/SIM, and Face ID** remain not implemented.

---

## Milestone (2026-12-06)

Demo from **2026-12-06** on **Samsung Galaxy Z Fold4 (`SM-F936B`, iOS 27.2.1 `24B91034` / `iPhone19,4`)**: **Home Screen**, **opening apps**, **Wi-Fi**, and **Control Center**. UI is still slightly laggy on `kgsl-svm`; a zero-copy `kgsl-vbo` renderer is built and host-tested, pending on-device verification.

https://github.com/user-attachments/assets/f8e98ebb-fdb5-4bd8-8a6a-9f1b3f9132be

---

## Hardware & Guest Target

| Item | Detail |
|---|---|
| Host Device | Samsung Galaxy Z Fold4 (`SM-F936B`, board `q4q`, platform `taro`, SoC `SM8475` 8 cores: 4E + 3P + 1 Prime, 39-bit VA) |
| Host GPU | Qualcomm Adreno 730 via `/dev/kgsl-3d0` (`kgsl-svm` + `metal2vulkan-rt` + Mesa Turnip) |
| Guest Target | iOS 27.2.1 build `24B91034` (`iPhone19,4` / `V68AP` — iPhone Duo profile) |
| XNU Kernel | Source-built `xnu-12377.121.6-ios-27.2.1-24B91034-bdb45175b5ca` (`arm64`) |
| Android Companion App | Private |

---

## How OneOS → OneiOS → iOS Works on Galaxy Z Fold4

Switching a rooted Galaxy Z Fold4 into iOS requires **no bootloader/kernel flashing**: One UI's Linux kernel keeps running, while **OneOS** temporarily stops One UI's Android framework (`zygote`, `system_server`) and leaves Samsung's Project Treble vendor HALs active. **OneiOS (`xnuhost`)** then runs a source-built Apple XNU kernel inside a Linux process on top of that kernel, and launches each iOS 27.2.1 process as a Linux child task whose system calls and faults are caught by a tiny bare-metal `stub` and routed back into XNU.

```text
+-----------------------------------------------------------------------+
|  [Layer 6]  iOS 27.2.1 Userland (iPhone19,4 / iPhone Duo, 24B91034)   |
|             launchd, backboardd, SpringBoard (2007x2412@3x /          |
|             1878x2256@3x, FloatingDock) + NativeAdrenoMetal           |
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
|             8 vCPUs (core_ctl un-isolated, walt tuned), ARMv9.5 CSSC  |
|             lowering, kgsl-svm GPU bridge, inner/cover display & pen  |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  [Layer 3]  OneOS Switcher (Private OneOS APK + KernelSU Root)        |
|             Stops One UI framework, launches xnuhost, and arms        |
|             Vol Up + Vol Down chord to return to One UI in place      |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  [Layer 2]  Unchanged One UI Linux Kernel + Treble Vendor HALs        |
|             Zero flashing; keeps SurfaceFlinger, /dev/kgsl-3d0,       |
|             evdev (no side-key grab), Wi-Fi/BT/audio HALs & core_ctl  |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  [Layer 1]  Samsung Galaxy Z Fold4 Hardware (SM-F936B / q4q)          |
|             SM8475 (Snapdragon 8+ Gen 1), Adreno 730 (FD725),         |
|             1812x2176@120Hz inner + cover panels, S Pen, hinge        |
+-----------------------------------------------------------------------+
```

---

## Port Status & Roadmap (`SM-F936B`)

### ✅ Works

| Area | Status | Verified Details |
|---|---|---|
| Boot & iPhone Duo UI | ✅ Works | Boots **iOS 27.2.1 (`24B91034`, `iPhone19,4` / iPhone Duo)** to Lock Screen, Home Screen, app launches, and Control Center (`2007x2412@3x` guest frame mapped onto inner `1812x2176@120` panel; UI still slightly laggy on `kgsl-svm`). |
| 3D GPU (`kgsl-svm` + Metal + Turnip) | ✅ Works | `NativeAdrenoMetal.bundle` (`iPhone19,4 24B91034`) + `metal2vulkan-rt` + Mesa Turnip (`FD725` / Adreno 730, `63.00 GiB` iocoherent SVM window at `0x1000000000`, `124–900 MHz`, `gpu-anim-hold-ms=1500`) composites SpringBoard with `0` `ENOMEM` and `0` GPU page faults. |
| Display Output | ✅ Works | `1812x2176@120` inner panel (`display-ack=send`, AHB direct copy) and cover backlight + portrait fallback fixed. |
| Touch & S Pen | ✅ Works | Primary inner touchscreen (`sec_touchscreen`) and `sec_e-pen` digitizer with pressure (`0..4095`), distance (`0..255`), and tilt working live. |
| Wi-Fi & AirDrop / AirPlay | ✅ Works | `wlan0` AF_PACKET + vendor HIDL `ISupplicant` joins and transfers data cleanly; `wifip2pd` / `airplayd` visibility enabled. |
| Bluetooth | ✅ Works | Android 12 vendor HIDL `IBluetoothHci@1.0` initializes controller cleanly and receives LE advertising packets. |
| Audio Output | ✅ Works | `oneios-audio` AAudio MMAP exclusive (`48000 Hz` stereo, `599` frames / `12 ms` measured latency, `0` underruns in Boot 22). |
| Haptics & Hardware Video Encode | ✅ Works | `sec_vibrator_inputff` sine haptics and Qualcomm MediaCodec `c2.qti.hevc.encoder` (`encoder-10bit=8bit`). |
| Sensors (IMU & Light) & Battery | ✅ Works | Qualcomm SSC/QRTR (`service 400`) `lsm6dso` accel/gyro/mag + `TCS3407 Light` ALS (`sensors-hz=25` + host ODR downsampling `should_emit_motion`), plus `/sys/class/power_supply` battery reporting. |
| `ARMv9.5` / `FEAT_CSSC` Lowering & Stability | ✅ Works | `mlock2(MLOCK_ONFAULT)` trampoline/shadow/subcache pools (`+0/+0` unlowered traps in Boot 22), shadow copy-on-patch execution, `0` kernel panics, `0` unexpected guest exits. |
| CPU Topology, Memory Tuning & Return | ✅ Works | Reversible Qualcomm `core_ctl` un-isolation (`cpu4 2→3`, `cpu7 0→1`), `walt` governor tuning (`up=0`/`down=20000`), `ram-gpu-reserve=1536M` holding `2.7–3.1 GiB` host `MemAvailable`, reversible `takeover-swappiness=10`, and clean Volume Up + Volume Down return to One UI. |

### 🟡 Partial

| Area | Status | Current State & Active Fix |
|---|---|---|
| UI Smoothness / Zero-Copy GPU (`kgsl-vbo`) | 🟡 Partial | UI animations and app opens are still slightly laggy on `kgsl-svm` per-frame page scans. **Active fix:** zero-copy `kgsl-vbo` renderer (`/dev/dma_heap/system` + `KGSL_MEMFLAGS_VBO`, `BIND_RANGES`) is built and host-tested, awaiting on-device verification. |
| Dual-Panel & Cover-Screen Hinge Switching | 🟡 Partial | Cover touch (`sec_touchscreen2`) and `SW_LID` hinge mapping pass host unit tests (`8 passed`); live inner ↔ cover display handoff during iOS sessions is still pending. |

### ❌ Not Ready

| Area | Status | Planned Work |
|---|---|---|
| Camera | ❌ Not Ready | Standalone `ICameraProvider` probed; live iOS session camera graph / preview not wired for Fold4 yet. |
| Cellular / SIM / Telephony | ❌ Not Ready | No modem or SIM passthrough (Wi-Fi-only guest). |
| Face ID / Biometrics | ❌ Not Ready | No TrueDepth hardware or biometric bridge; out of scope for now. |

> **Diagnostics note:** Use `oneios-tool` release assets on device (`adb` / `su`) to pull `xnuhost.log` and `ioslog` snapshots without third-party Apple artifacts.

---

## Credits & Upstream Projects

- **Source code:** [`jinkun1998/OneiOS`](https://github.com/jinkun1998/OneiOS) (public, MIT License)
- **[akshaynexus/OneiOS](https://github.com/akshaynexus/OneiOS)** — Upstream OneiOS runtime, XNU hosted patches, prelink pipeline, and GPU bridge.
- **[fahadalijaved/OneOS](https://github.com/fahadalijaved/OneOS)** — Upstream OneOS dual-boot switcher app (`jinkun1998/OneOS` fork).
- **License:** jinkun1998's Galaxy Z Fold4 port files, configurations, and additions in this repository are licensed under the **MIT License** ([LICENSE](LICENSE)) — anyone is free to use, copy, modify, and redistribute them. Upstream open-source components (Apple XNU APSL 2.0, UniXNU / Droid-VM BSD-2-Clause-Patent, `akshaynexus/OneiOS` MIT, Mesa Turnip MIT, `metal2vulkan` / `metal2vulkan-rt` GPL-2.0-or-later / LGPL-3.0-or-later, NativeMetal / NativeAdreno / AdrenoPM4 MIT) remain under their own licenses as listed in [NOTICE](NOTICE).
