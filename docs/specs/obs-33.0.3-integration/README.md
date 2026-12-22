# OBS 33.0.3 integration and local installation — 2026-12-22

Owner request: check upstream, update the local version, keep the fork's changes.

## Merge

Branch `sync/33.0.3` (from `sync/33.0.1`), upstream tag `33.0.3` merged as `c7d963af8`: 23 upstream
commits (the 33.0.2 and 33.0.3 hotfixes). 33.1.0-beta1 is a pre-release and was not taken.

| Conflict | Resolution |
|---|---|
| `plugins/obs-browser` | Pooled-texture repair cherry-picked unchanged onto upstream 2.27.6 as `c9bcb22`. Pushed to `Marssvoodoo/obs-browser` as `voodoo/cef-pooled-texture-fix-2.27.6`. |
| `plugins/obs-outputs/mp4-output.c` | Fork version kept. Upstream's 33.0.2 split fix makes the same correction; the fork also has chapter placement. |
| `libobs/obs-config.h` | Upstream's patch version 3. |
| `CMakePresets.json` | Merged without conflict; `OBS_VERSION_OVERRIDE` set to 33.0.3-perf. |

## Build

- 33.0.3 pins toolset `v143,version=14.44` because 33.0.2 crashed on some older CPUs. The pin is in
  the source, but the local build used the existing `build_x64` cache and the default toolset (MSVC
  14.52, as for 33.0.1). `cmake --preset windows-x64` needs the 14.44 ATL component, which is not
  installed here (obs-qsv11 includes `atlbase.h`). Install it before building a release for other PCs.
- Configure: `cmake -S . -B build_x64 -DOBS_VERSION_OVERRIDE=33.0.3-perf`. CEF 150 v2 (Chromium
  150.0.7871.287).
- Clean RelWithDebInfo build: exit 0, 0 errors, 2 min 13 s, with
  `--parallel 12 -- -p:UseMultiToolTask=true -p:EnforceProcessCountAcrossBuilds=true -p:MultiProcMaxCount=26`.
  From Git Bash use `-p:`, not `/p:`, which gets rewritten as a path.

## Evidence

- CTest 8/8 passed.
- Portable recording, 1080p60 NVENC H.264, Hybrid MP4, 1-minute split, animated browser source: the
  first file is 62.507 s (3,750 frames), the first keyframe after the limit. 0 frames skipped in
  rendering or encoding. Both files decode without errors.
- Portable close with a copy of the real scene collection: 3 of 3 closed in 1.4-1.5 s.
- Installed OBS, real profile: started, same 56 modules and same load failures as the 33.0.1 log of
  2026-12-21, StreamFX, Move, Source Copy, StreamUP and jrDockie loaded, closed in 1.3 s, exit 0.

Findings:

- Portable runs with the copied scene collection exit with 0xC0000409 after the final log line. The
  33.0.1 build does the same. The installed copy does not. Cause not investigated.
- Without the FFmpeg 61 DLLs beside `obs64.exe`, StreamFX fails to load and the "Plugin Errors" dialog
  blocks the main window from closing. That is not a shutdown hang.

Not exercised: streaming, virtual camera, YouTube sign-in, WebGPU content, VST3 rescan.

## Installation

- Release `L:/Coding/_obs_releases/20261222-obs-33.0.3/`, source commit `c7d963af8`, payload 2,365
  files (manifest SHA-256 `31210C4CB6A22BA6A0416370FEA7C48726D805424EA428E25A0AFE815207DA20`).
- Installer `L:/Coding/_turnover/obs-deploy-obs-33.0.3-20261222.ps1`, run elevated at 16:38 CST.
- Independent readback: 2,365/2,365 payload files match, 11,844/11,844 other files unchanged.
- Rollback, only on request and with OBS closed: copy
  `L:/Coding/_obs_install_backup/obs-studio-pre-33.0.3-20261222/` (14,207 files) over the installation
  and `obs-profile-pre-33.0.3-20261222/` (23,578 files) over `%APPDATA%/obs-studio`.
