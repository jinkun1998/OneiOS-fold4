# Changelog — Galaxy Z Fold4 OneiOS Port

Tracking all Galaxy Z Fold4 (`SM-F936B`, `SM8475`) runtime, kernel profile, and OneOS Android companion milestones.

> **Verification policy:** Entries below explicitly distinguish **phone-booted** builds (verified on `SM-F936B`) from **host/unit-tested only** commits. No Galaxy S24 Ultra (`SM8650`) defaults were altered.

---

## [v0.1.57-fold4.3] — 2026-12-05 (Phone-Booted on `SM-F936B`)

Performance and stability release for Galaxy Z Fold4 (`SM-F936B`, `SM8475`, Adreno 730) running iOS 27.2.1 (`24B91034`, `iPhone19,4` iPhone Duo). Cleanly built from [`jinkun1998/OneiOS@11752628`](https://github.com/jinkun1998/OneiOS/commit/11752628b399536f4a143b9abdd4169cd347e379) (`"dirty": false`).

### Measured Fold4 Phone-Boot Comparison (`v0.1.57-fold4.2` -> `v0.1.57-fold4.3`, `513.5 s` session + clean `One UI restored in place (74 s)`)
- **KGSL-SVM memory stability**: `30` `ENOMEM` errors / `212` GPU problems (`v0.1.57-fold4.2`) -> **`0` `ENOMEM` errors** and **`0` `buffers refused for host memory`**.
- **GPU & display latency**: upload ~`19 ms` (`v0.1.57-fold4.2`) -> `kgsl-svm` fence mean `8.7–13.0 ms` (`up 10.1–12.3 ms`, `dl 6.6–7.1 ms`), sustained `21.8–29.4` guest frames/s (peaking `34.3/s`), `display` helper copy mean `8.1–8.8 ms`.
- **ARMv9.5 CSSC trap rate**: ~`17.52M / 60 s` (pre-patch `v0.1.57-fold4.2`) -> **`79,622` to `1,762,119 / 60 s`** (`>20x` reduction, `+167` to `+1762` live CSSC sites patched per 60 s window; `68 -> 0` kernel emulated later in session).
- **Task traps & containment**: `21` fatal `0x1e4377424` traps (`v0.1.57-fold4.2`) -> `0` panics, `0` jetsam kills, `4` late `0x1e266f424` (`0x201ac0`) traps, `1` `hosted cs:` mismatch (`pid 200` at `+385.0 s`), `2` isolated GPU page faults (`slice 32` / `slice 31`) cleanly contained/respawned.
- **Touch verified**: `input: touch: 282 frames in 2690 ms` (`+409.6 s`).

### Highlights & Source Commits ([`11752628`](https://github.com/jinkun1998/OneiOS/commit/11752628b399536f4a143b9abdd4169cd347e379)) *(phone-booted on `SM-F936B` + host/on-device unit-tested)*
- **ARMv9.5 / CSSC Lowering & Lazy Host Patching** (`runtime/core/src/insn.rs`, `runtime/abi/src/stub.rs`, `runtime/xnuhost/stub/src/main.rs`, `runtime/xnuhost/src/{arm64_emu,cpu,hostcalls,sysreg,task}.rs`):
  - Added `PACM`/`PACIBSP`/`PACIASP` Pass-1 span proving, multipage and same-page epilogue lowering, and DSC pure-zero tail-page slack preference without mutating Mach-O headers/load commands.
  - Wired lazy stub-to-host CSSC patch requests (`emu_stub_v95_cssc_req_pc`/`insn`), `pa_to_unslid` slide learning, `pending_exec_pages` replay (`V95_CSSC_DEFERRED_CAP = 4096`), broadened stale I-cache self-healing in the stub, and 60 s `v95:` telemetry.
- **KGSL-SVM `ENOMEM` & NEON XXH3 Performance Fixes** (`runtime/xnuhost/src/gpu3d_kgsl_svm.rs`, `uapi.rs`):
  - Fixed 3 `ENOMEM` retired-VA / `ctx_destroy` teardown races.
  - Replaced scalar `crc32cx` hashing with NEON XXH3 (`page_hash_neon`), added contiguous sync entry coalescing (`coalesce_entries`), contiguous `svm.ptr` write-back fast path, next-entry prefetching, `CHUNK_BYTES = 256 KiB`, and `sync_worker_count() = 4..=6` (`6` on SM8475).
- **iPhone Duo Identity & `core_ctl` Affinity Refresh** (`runtime/loader/src/machine.rs`, `runtime/xnuhost/src/{imageset,session/{board,bridges,host}}.rs`, `runtime/bridges/cpu/`):
  - Added `Machine::large_format_phone` / `target_sub_type` (`iPhone19,4` / `V68AP` / `iPhone Duo`) and periodic `bridges::core_ctl_tick()` vCPU affinity refresh.
- **Test Verification**:
  - *Host-tested*: `xnuhost-abi` (`13` unit + `5` header tests), `rustfmt --check`, `.github/scripts/check-invariants.sh`.
  - *On-device Fold4 binary unit tests*: `insn::tests` (`17/17`), `arm64_emu::tests` (`25/25`), `gpu3d_kgsl_svm::tests` (`26/26`), `xnuloader` (`5/5`), `onebridges cpu` (`3/3`), `xnuhost imageset` (`6/6`).
- **Companion App ([`jinkun1998/OneOS@a037f6d`](https://github.com/jinkun1998/OneOS/commit/a037f6dd))**: PAT-free `OneOS` Fold4 APK (`versionCode 318`, `0.5.189-fold`) unit-tested and installed on `SM-F936B`.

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
