<p align="center"><img src="assets/simbuttonbox.png" alt="SimButtonbox — Your old phone. Your new racing gadget." width="720"></p>

# SimButtonbox

**No extra hardware. No extra cables. Just race.**

Turn your Android phone or tablet into a wireless button box for PC sim racing. The free Windows companion receives commands from your Android device and forwards vJoy button inputs and keyboard shortcuts directly to your PC. Configure game bindings in the simulator itself; no game-specific action mapping is needed on the server.

## Download

[Windows releases](https://github.com/standby929/simbuttonbox-release/releases)

The current Windows alpha is version **v0.1.0-alpha.5**. Download the Windows x64 ZIP and its SHA-256 checksum from the Releases page. This is a self-contained build; no separate .NET runtime installation is required.

The project is currently in alpha testing. The Android app is not yet publicly available on Google Play and is required for live buttonbox use.

> **Important for existing testers:** Windows and Android **0.1.0-alpha.5** must be installed together. The input protocol has changed and older clients are not compatible. Previous custom Android button layouts are not migrated; check your simulator bindings again after updating.

## Features

- QR or manual pairing with verification and PIN.
- Multiple Android devices connected simultaneously.
- Game-independent vJoy and keyboard input forwarding, with configurable vJoy device selection.
- Android Free: 12 fixed controls, supported live button feedback and a dedicated flag display.
- Android Pro: custom button groups and layouts, selectable vJoy inputs or keyboard shortcuts, customizable appearance, optional telemetry feedback and flag effects.
- Isolated Android demo mode for trying Pro features without a Windows connection or purchase.
- Live telemetry, supported flags and penalties from Le Mans Ultimate.
- English and Hungarian interface.
- Built-in help and third-party license documentation.
- Automatic startup and manual update checks through GitHub Releases (manual installation).

## Game compatibility

The core buttonbox does not depend on a particular racing simulator. It works with PC games that accept the selected vJoy inputs or keyboard shortcuts. Bind them in each game's control settings. Live telemetry, automatic button-state feedback and live flag displays currently require **Le Mans Ultimate** and supported telemetry data. Other games can be controlled without telemetry; a dedicated telemetry integration is not implied.

Pro is planned as an optional one-time Google Play purchase, not a subscription. Purchasing is not yet publicly available.

## Getting started

See the [Windows setup guide](INSTALLATION.md). The Windows server must remain running while racing.

## Documentation

[Installation](INSTALLATION.md) · [Changelog](CHANGELOG.md) · [License](LICENSE.txt) · [Privacy information (draft)](PRIVACY.md) · [Third-party notices](THIRD-PARTY-NOTICES.md)

This repository distributes compiled releases and documentation only. SimButtonbox is proprietary software, not an open-source project. Not affiliated with the developers of Le Mans Ultimate or vJoy.
