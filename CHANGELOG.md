# Changelog — Galaxy Z Fold4 OneiOS Port

Tracking all Galaxy Z Fold4 (`SM-F936B`, `SM8475`) runtime, kernel profile, and OneOS Android companion milestones.

> **Verification policy:** Entries below explicitly distinguish **phone-booted** builds (verified on `SM-F936B`) from **host/unit-tested only** commits. No Galaxy S24 Ultra (`SM8650`) defaults were altered.

---

## [v0.1.57-fold4.2] — 2026-12-04 / 2026-12-05 (Phone-Booted on `SM-F936B`)

First public PAT-free release mirror on `jinkun1998/OneiOS-fold4`. Reaches interactive **iOS 27.2.1 (`24B91034`, `iPhone19,4`) SpringBoard UI** with `kgsl-svm` 3D GPU and returns cleanly to One UI.

### Highlights & Source Commits
- **`7036d233` — `fold4: fix core_ctl 1E+6P oversubscription and held display DONE acks`** *(phone-booted on SM-F936B)*
  - `runtime/bridges/cpu/topology.rs`: clamp E-core vCPU count up so P vCPUs do not exceed physical P cores on 4E+4P SM8475 (fixing `1E+6P` oversubscription).
  - `runtime/xnuhost/src/config.rs`: recover present host core count under Qualcomm `core_ctl` isolation so vCPU8 is preserved.
  - `runtime/display/src/xhd/run.rs`: reply `DONE_UNCHANGED` immediately to held direct frames while `hold_first` waits on `session/ready` (100 ms display timeout spikes reduced from 133 to 1; `launchd` first line `+110.6 s` → `+60.1 s` in subsequent boot).
- **`8ca0b227` — `fold4: fix arm64e subtype 12, KGSL SVM 39-bit VA probe, cover backlight, and portrait fallback`** *(phone-booted on SM-F936B)*
  - Fixed `arm64e` subtype 12 execution compatibility, `kgsl-svm` 39-bit VA probing on Snapdragon 8+ Gen 1, cover display backlight wake, and portrait display geometry fallback.
- **`a3349337` — `kernel(0116): allow arm64e binaries when hosted_arm64e_slices_on() on 39-bit VA hosts`** *(phone-booted on SM-F936B)*
- **`9f32db49` — `xnuhost/stub: fall back to system LLVM tools when NDK is absent`** *(host-tested)*
- **`922084ce` — `oneios-ios: treat dyld_shared_cache_arm64e_x1 as arm64e-ios in tbds and document 24B91034 Metal bundle build`** *(host-tested & used to build `NativeAdrenoMetal.bundle` for `24B91034`)*
- **`dee7b472` — `fold4: wire iOS 27.2.1 24B91034 (iPhone19,4), HIDL Wi-Fi, and dual-touch/hinge support`** *(phone-booted on SM-F936B)*
  - Wired `24B91034` (`v68ap` / `iPhone19,4` iPhone Duo) XNU prelink/layout tables, `FEAT_PAuth_LR` (`pacibsppc`) lowering, `emulate_v95` SIGILL fallback, cover panel + `SW_LID` hinge input handling, and HIDL `IWifi` / `ISupplicant` fallback alongside `NativeAdrenoMetal` hooks.
- **`0fd7724d` — `port(fold4): add Galaxy Z Fold4 host support, KGSL SVM floor probe, and iOS 27.2.1 (24B91034) iPhone Duo profiles`** *(phone-booted in later integrated builds)*
  - Added `galaxy-zfold4` (`SM-F936`, `q4q`, `SM8475`) host profile, `ios-27.2.1-iPhone19,4.toml`, `device-iphone19,4.toml`, and initial `kgsl-svm` floor probe.

### OneOS Android App Companion Changes ([`jinkun1998/OneOS`](https://github.com/jinkun1998/OneOS/tree/feature/fold4-oneios-support))
- **Public release migration & PAT removal** *(unit-tested & APK-verified)*:
  - Removed `ONEIOS_GITHUB_TOKEN` / `Authorization: Bearer` private API download code and `local.properties` token injection.
  - Pointed `OneiosReleases.FOLD4_REPO` to `jinkun1998/OneiOS-fold4`.
