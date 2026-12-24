# AirBridge — Source Audit

Audit date: 2026-12-24  
Upstream source: https://github.com/localsend/localsend  
Source archive commit: `c9c3e3fc01fbf96a835838b067a30f51787344bc`

## Verified project structure

- `app/`: Flutter application and platform runners.
- `packages/core/`: Rust transfer protocol, HTTP and cryptographic core.
- `packages/localsend_isolates/`: Dart/Rust bridge and background networking.
- `server/`: WebRTC signaling server.
- `cli/`: Rust command-line client.
- Root Cargo and Dart workspaces coordinate the packages.

## Requirements already present in upstream

| AirBridge requirement | Source evidence | Assessment |
|---|---|---|
| Windows / macOS / Android / iOS | `app/windows`, `app/macos`, `app/android`, `app/ios` | Platform projects exist; builds still need validation. |
| Device discovery and transfer | Rust core + isolates + app providers/controllers | Existing implementation; preserve it. |
| Favorite devices | `FavoriteDevice`, `favoritesProvider`, device details and send tab | Existing feature; can reuse. |
| Receive history | `ReceiveHistoryEntry`, `receiveHistoryProvider`, `ReceiveHistoryPage` | Existing receive-only history. |
| Chinese / Korean / English | `app/assets/i18n/zh-CN.json`, `ko.json`, `en.json` | Translation files exist; verify completeness and UI. |

## Gaps for AirBridge

1. A unified send-and-receive transfer history is not present in the inspected persistence model. Current history is receive-side (`ls_receive_history`).
2. App branding still says LocalSend in app title and native platform metadata. A complete rebrand must update display names, icons, package/bundle IDs, deep links/share extensions, desktop executable names and platform entitlements consistently.
3. A new AirBridge visual design has not yet been implemented.
4. The current language files exist, but translation completeness and terminology consistency need review.
5. Build and runtime tests have not been run in this environment.

## Architecture constraints from repository guidance

- Use the pinned Flutter version in `.fvmrc` (3.41.9) and the repository's FVM workflow.
- State management is Refena, not Riverpod.
- Networking is implemented in Rust and background isolates; do not replace or bypass it casually.
- Run Rust core checks with `--features full`.
- The repository's `AGENTS.md` says AI-generated contributions to the upstream project are disallowed except for bug fixes, very small changes, or demonstrated expertise. AirBridge should remain a separate downstream project; do not submit AI-generated changes as upstream contributions.

## Build environment result

At audit time, `flutter`, `dart`, and `cargo` were not available on PATH in the current execution container. The source archive also does not contain an initialized Git checkout or Flutter SDK submodule. Therefore no build, analyzer, test, signing, or device validation is claimed.

## License note

The root `LICENSE` is Apache License 2.0. Before redistributing a modified build, retain the license and applicable notices, identify modified files, and review third-party notices and assets. Do not imply AirBridge is an official LocalSend release or use LocalSend branding as the AirBridge identity.
