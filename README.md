# GTA 5 Texture Pack

<img src="media/icon.svg" alt="GTA 5 Texture Pack icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Compact x64 release focused on local presets, clean extract flow and optional GPU backends.**

This package delivers GTA 5 Texture Pack as a compact portable build. Layout and settings are stored locally, which makes it easy to move the folder or keep several working versions on the same machine.

Optional modules load only when referenced from the active profile, which keeps idle memory use lower on machines that only need the base path. Logs and temporary files stay under the install root by default.

**Direct download:** [https://riftex.cc/r/gta-5-texture-pack](https://riftex.cc/r/gta-5-texture-pack)

- SHA-256 checksums listed next to each asset
- Release page with ZIP builds
- Version badge on the release header
- Portable x64 package (no installer)

### 📊 & Runtime Status
| Item | State | Detail |
| --- | --- | --- |
| Win10 / Win11 | Supported | 22H2 / 23H2 / 24H2 |
| x64 portable | Supported | No system installer |
| Profile store | Supported | Local JSON |
| Hot reload | Supported | Built-in |
| Optional GPU | Supported | Per profile |

Drop extra backends into `extensions` when needed.

## Key Features
### 📦 Usage Modes
- Portable x64 folder, no system installer required.
- Side-by-side version folders for testing.
- Profiles kept under the install root by default.

### 🎯 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.

### 🧩 Profiles & Config
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.

## Default Configuration Profile

```json
{
  "package": "gta-5-texture-pack-portable",
  "target": "GTA 5 Texture Pack",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `gta-5-texture-pack` | Release archive |

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Install Notes

1. Grab the archive from the [release page](https://riftex.cc/r/gta-5-texture-pack).
2. Unzip to a local directory you control.
3. Run the main binary; no elevated installer step is required for the base path.
4. Persist a profile after the first successful session.

Side-by-side testing is supported: keep older folders intact until the new build is verified. Profiles stay local unless you move them yourself.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Workflow Tips
- Keep a known-good folder while testing a newer archive.
- Export profiles before major layout experiments.
- Point cache to a fast SSD when libraries grow beyond a few thousand items.
- Use read-only mode on shared lab machines to avoid accidental writes.

## Environment Variables
- `PACKAGE_CACHE` redirects the cache directory.
- `PACKAGE_PROFILE` forces a specific profile file on startup.
- `PACKAGE_LOG_LEVEL` accepts `info`, `debug` or `trace`.
- Unset variables fall back to defaults next to the executable.

## File Layout
```
./
  app.exe
  profiles/
  cache/
  logs/
  extensions/
  media/
```
Leave system directories untouched; everything stays inside this tree by default.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime is present.
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.

## Search Tags & Compatibility

`gta-5-texture-pack-portable` · `gtav-mod` · `install-gta-5-texture-pack` · `radio-station-mod` · `guide-gta-5-texture-pack` · `gta-5-texture-pack-latest` · `portable-mod` · `mod-menu-pack` · `gta-5-texture-pack-2026` · `gta-5-texture-pack-download` · `mod-menu-2026` · `gta-5-texture-pack-for-pc` · `asi-loader` · `single-player-mod` · `setup-gta-5-texture-pack` · `vehicle-mod` · `gta-5-texture-pack-x64` · `script-hook` · `download-gta-5-texture-pack` · `gta5-tools`

### Topics
`install-gta-5-texture-pack` · `radio-station-mod` · `guide-gta-5-texture-pack` · `gta-5-texture-pack-latest` · `portable-mod` · `mod-menu-pack` · `gta-5-texture-pack-2026`
