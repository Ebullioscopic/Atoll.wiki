# Getting Started

This guide will help you set up and start using Atoll on your MacBook.

## Requirements
- **macOS Sonoma 14.0** or later.
- **MacBook with a notch** (14-inch and 16-inch MacBook Pro models).
- **Xcode 15.0** or later with Swift 5.9 toolchain.
- **Administrative privileges** for enabling system monitoring features.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Ebullioscopic/Atoll.git
   cd Atoll
   open DynamicIsland.xcodeproj
   ```
2. Select your Mac as the run destination in Xcode.
3. Build and run the project (Command + R). Grant any permissions requested.
4. The Atoll icon will appear in the menu bar. Hover near the notch to activate the interface.

## Allowing unsigned apps (Gatekeeper)
If you run a locally built copy of Atoll (or a binary that isn't signed by Apple/Developer ID), macOS Gatekeeper may block it and show a warning that the app is from an "unidentified developer" or may be unsafe. Use one of the options below to allow Atoll to run:

- System Settings (recommended):
   1. Open **System Settings → Privacy & Security → General**.
   2. If Atoll was blocked, you will see a message near the bottom like "Atoll was blocked from use because it is not from an identified developer." Click **Open Anyway**.
   3. Re-open Atoll and click **Open** in the confirmation dialog.

- Finder (quick bypass):
   1. In Finder, locate the `Atoll.app` (for example in `~/Downloads` or `/Applications`).
   2. Right-click (or control-click) the app and choose **Open**.
   3. In the dialog that appears, click **Open**. This creates a one-time exception for the app.

- Terminal (advanced; remove quarantine attribute):
   - Remove the quarantine attribute that Gatekeeper sets (use with caution):
      ```bash
      sudo xattr -rd com.apple.quarantine "/path/to/Atoll.app"
      ```
   - Replacing `/path/to/Atoll.app` with the actual path (for example `/Applications/Atoll.app`). This permanently removes the Gatekeeper quarantine flag for that file.

## First Launch Setup
1. Select one or more user profiles (Developer, Designer, Light Use, Student) during onboarding.
2. Grant requested permissions for Camera, Calendar, Music, and Accessibility.
3. Complete the guided setup process.
4. Adjust settings as needed from the menu bar icon.

For more details, refer to the [Home](./Home) page.