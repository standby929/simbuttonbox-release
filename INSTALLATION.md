# Windows setup

## Requirements

- Windows 11 x64 (other Windows versions not yet verified).
- No separate .NET runtime installation required.
- Compatible vJoy driver for virtual joystick controls, with at least 12 enabled buttons on an available device (128 recommended for Pro).
- Matching SimButtonbox Android app and a shared local network.

> **Alpha.5 compatibility:** Use the Windows and Android 0.1.0-alpha.5 builds together. Alpha.4 and earlier clients use a different input protocol.

## Install and connect

1. Download `SimButtonbox-Windows-x64.zip` and `SHA256SUMS.txt` from the [Releases page](https://github.com/standby929/simbuttonbox-release/releases). Verify the checksum as described below, then extract the entire archive into a dedicated folder; keep all included files together.
2. Install a compatible vJoy driver from https://vjoy.pro/. Restart if requested. Close SimButtonbox before changing vJoy configuration. In Configure vJoy, enable an available device with at least 12 buttons (128 recommended for Pro). If another application uses it, configure a separate device. Check the device with `joy.cpl`.
3. Start `SimButtonbox.NativeHelper.exe`. If Windows shows a security warning, verify the origin and published checksum before proceeding. Do not disable security protections.
4. Connect your PC and Android device to the same local network. Allow the server through the firewall on trusted private networks only; do not expose it to the internet.
5. Scan the QR code in the Android app, or enter the displayed IP address and port manually. For manual pairing, open Manual connection on Windows and compare the verification codes on both devices; continue only if they match. Enter the six-digit PIN displayed on Windows before it expires. Keep the server running.
6. In Advanced, select an available vJoy device with sufficient button capacity, then apply the selection if needed. The server restarts when switching devices. Changing devices may require rebinding controls in the simulator.
7. Open the simulator's controls settings and bind the desired functions by pressing the corresponding Android buttons. There is no separate Windows action mapping step.

## Configure controls

### Free

Free has a fixed 12-button layout. The button labels are suggestions for what to bind in your simulator; the Windows server sends only the corresponding vJoy button number.

| vJoy input | Default button |
|---|---|
| B1 | IGNITION |
| B2 | ENGINE START |
| B3 | HEADLIGHTS |
| B4 | FLASHLIGHTS |
| B5 | BRAKE BIAS + |
| B6 | BRAKE BIAS − |
| B7 | TC + |
| B8 | TC − |
| B9 | WIPERS |
| B10 | CAMERA |
| B11 | REQUEST PITSTOP |
| B12 | MFD |

For each function that your game supports, select its binding in the game's control settings and press the matching Android button. A label does not automatically assign a function in a game.

### Pro

Create or edit a button group in the Android app and select an empty cell. Choose a vJoy button number or a keyboard shortcut, then customize its appearance and optionally assign telemetry feedback. The app uses the selected device's reported button capacity when connected. A vJoy number cannot be assigned twice in the same group; it may be reused in another group. Bind vJoy inputs in the simulator, or configure the relevant in-game or Windows keyboard shortcut as needed.

Android layouts are local to each device. If two devices use the same vJoy button number, the simulator sees the same input. Choose distinct numbers when independent inputs are needed.

Demo mode allows Pro layouts and simulated feedback to be tried without a live Windows connection or a purchase. It does not send inputs to Windows. Exit demo mode before using the live buttonbox.

### Live telemetry and flags

Button inputs work independently of telemetry. Games that accept the relevant vJoy inputs or keyboard shortcuts can be controlled even without a telemetry integration. Currently, live telemetry is supported for Le Mans Ultimate. In the Windows Game tab, select the telemetry source and enter an LMU driving session to receive supported live button states, flags and penalties. Other games do not display live telemetry feedback until an integration is available.

## Verify the download

In PowerShell, from the folder containing both downloaded files, run:

```powershell
$actual = (Get-FileHash .\SimButtonbox-Windows-x64.zip -Algorithm SHA256).Hash
$expected = ((Get-Content .\SHA256SUMS.txt -Raw).Trim() -split '\s+')[0]
$actual -eq $expected
```

The result should be `True`. If it is not, do not run the downloaded application. Download the files again from the official release page. The executable is currently unsigned; checksum verification confirms consistency with the published checksum, not a digital signature.

## Troubleshooting

Check the selected vJoy device in Advanced, network address, private-network firewall rules and the connected-device counter. If the device is busy, release it in the other application or configure another device in Configure vJoy, refresh the device list and apply a suitable available device. Existing pairing information is retained when switching devices. For LMU telemetry, enter a driving session and check the Game tab. Diagnostic logs can be enabled in Advanced and are stored under `%LOCALAPPDATA%\SimButtonbox\logs`. Review and redact sensitive information before sharing logs.

## Updating

The server checks for compatible updates at startup when an internet connection is available. You can also use **Check for updates** in the Help tab. An unavailable internet connection does not prevent normal server startup.

Updates are not installed automatically. If a newer release is available, open its release page, download the new ZIP and checksum, and verify the download. Close the server before extracting the new release into a separate folder. Keep a backup of the previous installation and settings. Follow version-specific release notes.

When updating from alpha.4 or earlier to alpha.5:

- Update both Windows and Android before racing; the new input protocol is not backwards compatible.
- Existing Android custom button layouts are not migrated to the new input model. Create them again using the new editor; do not clear all Android app data just to apply this update.
- The Free layout uses a new fixed vJoy numbering and button selection. Review and rebind the affected in-game controls. Windows-side action mappings from older versions are no longer used.
- The layout format changes independently of saved pairing information and purchase entitlement; a full app-data reset is not required.

Third-party license documents are included in the distribution and accessible from the Help tab.
