# AirBridge Phase 3 — Device discovery review and validation report

## Scope
This phase reviews the existing LocalSend discovery/send implementation and performs source-level checks on the downstream AirBridge Windows baseline. It does not claim a compiled or physical-network-tested application.

## Device discovery findings
- Device discovery is already implemented in `app/lib/provider/network/nearby_devices_provider.dart`.
- The send view model reads nearby devices from `nearbyDevicesProvider`.
- `app/lib/pages/tabs/send_tab.dart` renders the discovered devices and routes a tap to the existing send flow (`vm.onTapDevice`).
- The existing UI includes scanning controls, manual address sending, and favorites.
- Therefore, the safe next step is to restyle these existing device rows/cards, not implement a second discovery protocol.

## Additional Windows packaging correction
- Updated the Inno Setup installer product name and output filename to AirBridge.
- Updated the installer uninstall process lookup to `airbridge_app`.
- Changed the installer AppId to a new GUID so it does not collide with the upstream LocalSend installer.
- Changed the installer autostart registry value to `AirBridge`.

## Automated checks performed in this environment
- PASS: AirBridge home title is present in `receive_tab.dart`.
- PASS: online/offline status is rendered from the existing server state.
- PASS: Send button routes to the existing Send tab.
- PASS: receive-via-link entry point remains present.
- PASS: receive history page entry point remains present.
- PASS: nearby-device provider source exists.
- PASS: send tab reads and renders discovered nearby devices.
- PASS: Windows CMake target and executable name are `airbridge_app`.
- PASS: Windows native window title is `AirBridge`.
- PASS: Windows application manifest is well-formed XML.
- PASS: simplified Chinese, English, and Korean locale files exist.
- PASS: source archive ZIP integrity.

## Not run / blocked
- `flutter pub get`, `dart format`, `flutter analyze`, Flutter unit/widget tests, and Windows release build were NOT run because Flutter and Dart SDKs are not installed in this environment.
- Rust compilation/tests were NOT run because Rust/Cargo are not installed.
- Real LAN discovery and file-transfer tests were NOT run. They require at least two physical devices on the same reachable network, and this hosted environment cannot join the user's local network.
- Online GitHub CI was NOT triggered; no GitHub repository write permission or connected GitHub action is available in this task context.

## Required validation on a Windows development machine
Use the exact versions pinned by the repository (`.fvmrc` Flutter 3.41.9 and `rust-toolchain.toml` Rust 1.97.1), then run:

```powershell
cd app
flutter pub get
 dart format --output=none --set-exit-if-changed lib
flutter analyze
flutter test
flutter build windows --release
```

Then test with a second device on the same Wi-Fi: discover device, send one small file, send a large file, cancel a transfer, reject an incoming transfer, and verify the received file hash matches the source.

## License and provenance
This is an independent downstream modification based on LocalSend under Apache-2.0. Keep the upstream LICENSE and applicable notices. The AirBridge name and new installer identity do not imply endorsement by LocalSend.
