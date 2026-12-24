# AirBridge Phase 2 — AirDrop-style Home UI

## Implemented
- Replaced the LocalSend logo/large device-name landing composition in the receive tab with an AirBridge-branded home surface.
- Added a device glyph, online/offline state, local device alias, and available local network identifiers.
- Added a prominent Send action that switches to the existing send tab.
- Kept the existing receive server lifecycle, receive-via-link action, receive history entry point, advanced network information, and existing send/receive implementations.
- Reused existing localized strings for Online, Offline, Send, and Receive; no new translation keys were introduced.

## Intentionally unchanged
- Device discovery and transfer protocol.
- Receive confirmation and save flows.
- Existing favorites and receive history storage.
- Existing navigation and settings pages.

## Validation status
- Source-level edits completed.
- Flutter/Dart/Rust SDKs are not installed in this execution environment, so `dart format`, analyzer, tests, and Windows build have not been run.
- Before release, run `dart format lib/pages/tabs/receive_tab.dart`, `flutter analyze`, the existing test suite, and a Windows build using the Flutter version pinned in `.fvmrc`.
