# Roblox Game Copier

<img src="media/icon.svg" alt="Roblox Game Copier icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable toolkit with isolated profiles, optional extensions and side-by-side version folders.**

Roblox Game Copier is a portable toolkit focused on predictable startup and isolated config directories. Runtime options live next to the executable so each copy can keep its own presets without touching system-wide paths.

Config files are plain JSON next to the executable. Redirecting cache via an environment variable is supported when the install drive is constrained, and profile switches do not require a restart of the whole shell.

**Direct download:** [https://riftex.cc/r/roblox-game-copier](https://riftex.cc/r/roblox-game-copier)

- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Version badge on the release header

### 🛠️ Support and Development Progress Overview
| Component                | Status           | Notes        |
| ---------------------- | ---------------- |  ----------- |
| Windows 10 (22H2) | Supported | Built-in |
| Windows 11 (23H2/24H2) | Supported | Built-in |
| Portable x64 runtime | Supported | Built-in |
| Local profile store | Supported | Built-in |
| Hot-reload config | Supported | Built-in |
| Optional GPU backends | Supported | Profile |

If you need additional backends or parsers, keep them under the `extensions` folder and enable them from the active profile.

## Key Features
### 🚀 Performance
- Cache warm paths for faster panel open times.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks.

### 🌟 Compatibility
- Windows 10 22H2 and Windows 11 23H2/24H2 tested paths.
- Portable runtime does not write to Program Files by default.
- GPU backends stay optional and profile-gated.

### ✨ Usage Modes
- Portable x64 folder, no system installer required.
- Side-by-side version folders for testing.
- Profiles kept under the install root by default.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `roblox-game-copier` | Release archive |

## Getting Started

### Extract and run
1. Download the package from [https://riftex.cc/r/roblox-game-copier](https://riftex.cc/r/roblox-game-copier).
2. Unpack into a writable path such as `C:\Tools\RobloxGameCopier`.
3. Start the executable and open the settings panel once to confirm paths.
4. Write a profile so subsequent launches restore the same layout.

### Multiple copies
Each folder is independent. Copy `profiles` only when you intentionally want to share presets between builds.

### Restricted write environments
When the host policy blocks writes, point cache to a writable location via environment variable and keep the package tree read-only.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Design Goals
- Predictable startup without system-wide installers.
- Isolated config so multiple copies do not clash.
- Optional modules only when the active profile asks for them.
- Clear upgrade path via full archives instead of in-place patchers.

## Operator Checklist
1. Download the archive from the release page.
2. Extract to a writable path you control.
3. Launch once and save a profile.
4. Optionally redirect cache for large libraries.
5. Keep the previous folder until the new build is confirmed.

## Notes for Lab Setups
- Prefer separate folders per student or per test run.
- Disable write access to the binary tree when policies require it.
- Collect logs only from the local `logs` directory.
- Do not mix profiles between major version lines without a backup.

## Search Tags & Compatibility

`roblox-game-copier-latest` · `game-copier-2026` · `roblox-script-hub-2026` · `roblox-game-copier-download` · `roblox-game-copier-x64` · `install-roblox-game-copier` · `rbx-scripts` · `roblox-macro` · `roblox-game-copier-for-pc` · `roblox-script` · `roblox-game-copier-setup` · `script-pack-2026` · `place-copier` · `setup-roblox-game-copier` · `auto-farm` · `game-scripts` · `roblox-game-copier-portable` · `esp-overlay` · `roblox-tools` · `script-hub`

### Topics
`roblox-script-hub-2026` · `roblox-game-copier-download` · `roblox-game-copier-x64` · `install-roblox-game-copier` · `rbx-scripts` · `roblox-macro` · `roblox-game-copier-for-pc`
