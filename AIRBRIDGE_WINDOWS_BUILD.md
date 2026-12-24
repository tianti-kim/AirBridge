# AirBridge Windows 10/11 build

This downstream project uses the Flutter version pinned in `.fvmrc` (3.41.9).

## Automated build

The workflow `.github/workflows/build_airbridge_windows.yml` builds on a GitHub-hosted Windows runner and publishes two artifacts:

- `AirBridge-Windows10-11-x64-Setup`: unsigned Inno Setup installer (`AirBridge-Setup.exe`).
- `AirBridge-Windows10-11-x64-Portable`: portable Flutter Release bundle.

To run it, push this project to a GitHub repository you control, open **Actions → Build AirBridge for Windows 10/11 → Run workflow**, and download the artifacts after the run succeeds. The workflow does not use LocalSend's private signing credentials. Windows SmartScreen may show an unknown-publisher warning because the installer is unsigned.

## Local build on Windows

Install the Flutter SDK version pinned in `.fvmrc`, Visual Studio 2022 with the **Desktop development with C++** workload, Windows 10/11 SDK, Git, and Inno Setup. Then run:

```powershell
cd app
flutter pub get
flutter build windows --release
```

The app bundle is in `app\build\windows\x64\runner\Release`. To create the installer, copy the Release bundle and `app\assets\packaging\logo.ico` into a payload folder and compile `support\scripts\compile_windows_exe-inno.iss` with `ISCC.exe`, defining `SkipSignTool` and `SkipMsixHelper` and setting `PayloadDir` and `ResultDir`.

## Compatibility notes

- This is an x64 build. It is intended for supported 64-bit Windows 10 and Windows 11 systems.
- Test on a clean Windows 10 machine before public release; a successful CI build is not a substitute for an OS runtime test.
- The installer is unsigned. Obtain a code-signing certificate before broad public distribution.
- LocalSend protocol compatibility must be verified with real devices in both directions; it is not proven by compilation.
