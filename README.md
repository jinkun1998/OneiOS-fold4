# OneiOS-fold4

Port tracking, documentation, device manifest, and public runtime releases for running **iOS 27.2.1** (`24B91034`, `iPhone19,4` / iPhone Duo) side-by-side with One UI on a rooted **Samsung Galaxy Z Fold4** (`SM-F936B`, `q4q`, Qualcomm `SM8475` / Adreno 730, KernelSU).

This companion repository hosts the **Galaxy Z Fold4** tracking status, changelog, `devices.json`, and **PAT-free public GitHub Releases** required by the [OneOS](https://github.com/jinkun1998/OneOS/tree/feature/fold4-oneios-support) Android switcher app. Nothing is flashed: Android's kernel keeps running, OneiOS runs source-built XNU (`xnu-12377.121.6`) as a host process (`xnuhost`), and **no Apple files** are ever hosted in this repository or its releases.

[![Latest Release](https://img.shields.io/github/v/release/jinkun1998/OneiOS-fold4?label=Runtime%20Release&style=flat-square&logo=github&color=brightgreen)](https://github.com/jinkun1998/OneiOS-fold4/releases/latest)
![Device](https://img.shields.io/badge/Device-Galaxy%20Z%20Fold4%20%7C%20SM8475-555555?style=flat-square)
![iOS Target](https://img.shields.io/badge/iOS-27.2.1%20(24B91034%20%7C%20iPhone19%2C4)-007AFF?style=flat-square&logo=apple&logoColor=white)
![GPU](https://img.shields.io/badge/GPU-Adreno%20730%20%7C%20KGSL--SVM%20%2B%20metal2vulkan--rt-blue?style=flat-square)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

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

## Downloading Runtime Assets (for OneOS APK)

No GitHub token is required. Starting with the PAT-free `OneOS` Fold4 build, the APK fetches releases publicly from this repository (`jinkun1998/OneiOS-fold4`).

Each runtime release attaches:
- `oneios-runtime-<version>-arm64.tar.zst` — OneiOS runtime, XNU kernel (`24B91034`), `NativeAdrenoMetal.bundle`, `gpuaddon`, `lib/devices.json`, and profiles (`ios-27.2.1-iPhone19-4.toml`).
- `oneios-runtime-<version>-arm64.tar.zst.sha256` — SHA-256 verification file.
- `oneios-runtime-<version>-arm64.runtime.json` — Release manifest metadata.
- `oneios-tool-<version>-android-arm64` (+ `.sha256`) — Companion CLI binary for root adb/session tooling.

**Using the OneOS APK:**
1. Install the PAT-free OneOS Fold4 build from [`jinkun1998/OneOS`](https://github.com/jinkun1998/OneOS/tree/feature/fold4-oneios-support).
2. Open the **iOS 27** page → tap **Download runtime** (pulls the latest public release from `jinkun1998/OneiOS-fold4`).
3. Provide your own user-extracted iOS `27.2.1` (`24B91034`, `iPhone19,4`) IPSW image set when prompted on device. **No Apple binaries are provided here.**
4. Tap **Switch to iOS**. Hold **Volume Up + Volume Down** for 3 seconds at any time to return to One UI.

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
- Open-source kernel & Metal stack components: Apple XNU (APSL 2.0), UniXNU / Droid-VM (BSD-2-Clause-Patent), Mesa Turnip & `metal2vulkan-rt` (MIT / GPL-2.0+ / LGPL-3.0+), NativeMetal / NativeAdreno / AdrenoPM4 (MIT). See [NOTICE](NOTICE) and [LICENSE](LICENSE).
