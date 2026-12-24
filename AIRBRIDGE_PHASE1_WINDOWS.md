# AirBridge Phase 1 — Windows branding baseline

This is a downstream working copy based on LocalSend source archive commit `c9c3e3fc01fbf96a835838b067a30f51787344bc`.

## Changes made

- Changed the Windows CMake project and executable target name to `airbridge_app`.
- Changed the native Windows window title and file version resource product strings to `AirBridge`.
- Renamed the Windows executable manifest to match the new executable target and changed its package/application identity to `AirBridge.App` / `airbridgeapp`.

## Deliberately not changed yet

- Flutter/Dart package name and Rust bridge crate names. These are coupled to generated plugin and FFI naming and should only be changed with a coordinated migration.
- App icon, application ID across other platforms, translations, transfer-history data model, and UI.
- Transfer protocol, discovery, encryption, and Rust networking implementation.

## Validation status

Not built or tested. This execution environment does not have Flutter, Dart, Rust/Cargo, or the Windows build toolchain installed. The Windows manifest/package identity and executable target changes must be validated on a Windows machine with the pinned Flutter version (`3.41.9`) before release.

## License / provenance

Keep the upstream Apache-2.0 license and applicable notices. This is an independent downstream project; do not represent it as an official LocalSend build.
