# AirBridge — Development Plan

AirBridge is a separate downstream product based on the uploaded LocalSend source archive. The initial strategy is to preserve the proven transfer stack and replace/extend the product layer in controlled stages.

## Product scope

- Platforms: Windows, macOS, Android, iOS/iPadOS.
- Product identity: AirBridge (new app icon, app name, package IDs and platform metadata).
- UX: AirDrop-inspired device discovery, send/receive flow and transfer center.
- Languages: Simplified Chinese, Korean and English as first-class languages.
- Features: retain original transfer behavior; add unified sent/received history; retain and improve favorite devices.

## Delivery sequence

### Stage 0 — Baseline and reproducibility
- Keep the uploaded upstream source snapshot unchanged as the baseline.
- Initialize a separate AirBridge Git repository and record the upstream commit.
- Install Flutter 3.41.9 through FVM and the Rust toolchain required by the repository.
- Resolve dependencies, build the unmodified application and run existing tests before product changes.

### Stage 1 — Identity and design system
- Create AirBridge brand assets and theme tokens.
- Replace visible LocalSend branding consistently across Flutter and native platform projects.
- Select unique reverse-domain application identifiers before release; do not assume a proposed identifier is available.
- Keep protocol identifiers, method channels, share intents and app-group entitlements compatible until each migration is explicitly implemented and tested.

### Stage 2 — AirDrop-inspired UX
- Redesign home/device discovery, device cards, send selection, receive approval and transfer progress.
- Keep network discovery, encryption, HTTP endpoints and Rust/isolate boundaries intact.
- Support narrow mobile layouts and desktop window layouts.

### Stage 3 — Product features
- Add sent-transfer records and normalize send/receive events into a unified history model.
- Add history filters, details, retry/open-folder actions where safe and clear-history controls.
- Reuse existing favorite-device persistence and UI behavior; improve presentation rather than duplicate the feature.
- Audit and complete Chinese, Korean and English translations.

### Stage 4 — Verification and release
- Test same-network discovery and transfers across all target platform pairs.
- Test large files, batches, cancellation, refusal, interrupted Wi-Fi, app background/resume, permissions and duplicate filenames.
- Build signed/notarized release artifacts with the required platform accounts and certificates.

## Immediate next actions

1. Establish a reproducible build environment with Flutter 3.41.9, FVM and Rust.
2. Build and test the untouched baseline.
3. Create a separate AirBridge Git repository/branch.
4. Implement a small, testable branding change before larger UI work.
