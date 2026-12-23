# Changelog

Published versions and their changes are also documented on the [GitHub Releases page](https://github.com/standby929/simbuttonbox-release/releases).

## [0.1.0-alpha.6] - 2026-12-23

### Added

- Detailed server startup error dialogs with troubleshooting instructions.
- Automatic recovery from temporary startup failures.
- Identification of applications occupying vJoy devices, when available.
- Localized error messages in English and Hungarian.

### Improved

- vJoy device conflict handling.
- Network and TCP port error handling.
- Server status indicators and technical diagnostics.
- Help documentation for using vJoy alongside other applications.

### Fixed

- Server startup failures caused by busy vJoy devices no longer
  require restarting SimButtonbox after the device becomes available.

## [0.1.0-alpha.5] - 2026-12-16

### Added

- Game-independent input handling: direct vJoy button numbers and keyboard shortcuts, with a reported vJoy device capacity.
- Independent Android button configuration and optional telemetry feedback in the Pro editor.
- A revised fixed 12-button Free layout with brake bias, traction control, camera, pit stop request and MFD controls, plus a refreshed color palette.

### Changed

- Removed the Windows-side game-specific action mapping and function catalog synchronization.
- The Windows companion forwards inputs directly; users assign game functions in each simulator's control settings.
- Updated the Windows and Android help, and the Free/Pro comparison to describe the new input model.
- Live telemetry remains supported for Le Mans Ultimate. Buttonbox inputs do not require a telemetry connection.

### Improved

- Input press/release ordering and cleanup when switching groups, disconnecting or stopping the server.
- Shared input ownership across connected Android devices, preventing premature release of a shared input.
- Input capacity validation and prevention of duplicate vJoy numbers within a single Android button group.

### Compatibility

- **Breaking change:** requires the matching Windows and Android 0.1.0-alpha.5 builds. Earlier input protocols are no longer supported.
- Existing custom Android layouts are not migrated. Recreate Pro layouts with the new editor, and review or rebind controls in the simulator.
- The new Free layout sends vJoy buttons 1–12; the Windows-side mappings from previous versions are no longer used.
- The Android app remains in testing; public Google Play distribution and live Pro purchasing are not yet available.

## [0.1.0-alpha.4] - 2026-12-03

### Added

- Configurable vJoy device selection in the Advanced tab, with device status and button capacity.
- Saved device selection and server restart when applying a different device.
- Automatic selection of a suitable available device when no previous selection or legacy configuration is present.

### Fixed

- Improved recovery from vJoy device acquisition failures.
- Safer release of vJoy devices during server shutdown.

### Improved

- Detailed vJoy acquisition and release diagnostics.
- Device availability and button capacity validation.
- English and Hungarian help and status messages for vJoy configuration.

### Compatibility

- Existing Android clients remain compatible; no Android update is required.
- Changing the virtual joystick device may require rebinding controls in the simulator.

## [0.1.0-alpha.3] - 2026-11-27

### Added

- WebSocket support for removing unused custom keyboard action registrations.

### Fixed

- Improved cleanup of custom keyboard actions when buttons or button groups are deleted.
- Improved handling of modified keyboard shortcuts.
- Safe release of active keyboard inputs before removing custom action registrations.

### Improved

- Custom action lifecycle and resource management.
- Isolation of custom keyboard actions between connected Android devices.

### Compatibility

- Existing Android clients remain compatible.
- Immediate custom action cleanup requires an updated Android client.

## [0.1.0-alpha.2] - 2026-11-27

### Added

- LMU green flag detection at race start.
- Player-specific chequered flag detection.
- Drive Through (DT) penalty detection, including penalty reason.
- Stop & Go (SG) penalty detection, including penalty duration and reason.
- Automatic penalty clearance detection.
- Race Control information on the Windows server's Game tab.
- Extended WebSocket telemetry for Race Control events.

### Improved

- Race Control state management.
- Extended LMU telemetry diagnostics.

### Compatibility

- Existing Android clients remain compatible.
- Android visualization of the new Race Control signals will be introduced in a future mobile update.

## [0.1.0-alpha.1]

### Added

- Initial public alpha release of SimButtonbox Server.
- Wireless Android connectivity, secure QR and manual pairing, PIN authentication and automatic reconnection.
- Simultaneous connections from multiple Android devices.
- vJoy virtual joystick integration and Windows keyboard shortcuts.
- Configurable action mappings.
- Le Mans Ultimate telemetry and supported flag feedback.
- English and Hungarian localization, built-in help and startup splash screen.
- Centralized versioning and automatic and manual GitHub release checks.
- Offline-safe update error handling.
- Third-party license documentation.
- Self-contained Windows x64 distribution and SHA-256 checksum.

### Known limitations

- The Android application is not yet publicly available on Google Play.
- Windows 11 x64 has been tested; other Windows versions have not been verified.
- The Windows executable is not digitally signed.
- Updates require manual download and installation.
- This is an early alpha release and may contain undiscovered issues.
