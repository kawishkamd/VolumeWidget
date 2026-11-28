# VolumeWidget

A clean, open-source Android Volume Widget. 

The perfect trustworthy replacement if your phone's physical volume buttons are broken or unreliable. VolumeWidget provides quick access to your volume controls directly from your home screen.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

![Volume Widget Preview](widget.jpg)

## Features
- **Simple & Clean:** A modern interface with dark mode support.
- **Interactive:** Custom ripple animations and haptic feedback.
- **Open Source:** Completely transparent and trustworthy.

## Permissions
VolumeWidget requests exactly one permission:

| Permission | Why |
|---|---|
| `VIBRATE` | The haptic click when you tap + or − |

No internet access, no storage access, no analytics, no background services. The tap handler can't be triggered by other apps.

## Installation

- **[Obtainium](https://github.com/ImranR98/Obtainium)** (recommended — automatic updates): add the repo URL `https://github.com/kawishkamd/VolumeWidget` in Obtainium to install and auto-update straight from GitHub Releases.
- **Manual:** download the latest APK directly from the [Releases](https://github.com/kawishkamd/volumewidget/releases) page.

## Upgrading to v2.2 (new signing key)
v2.2 is signed with a new release key. Android **won't** update a v2.1-or-earlier install in place — you'll see a signature-mismatch error ("App not installed"). To move to v2.2:

1. Install the v2.2 APK.
2. Remove the old widget from your home screen and add the new one.
3. Uninstall the previous "Volume Widget".

This is a one-time step. Updates from v2.2 onward install normally.

## Upgrading from v2.0 or earlier
Starting with v2.1, the app ID changed from `com.example.volumewidget` to `io.github.kawishkamd.volumewidget`. Android treats this as a new app, so it **won't** update the old one in place:

1. Install the new APK.
2. Remove the old widget from your home screen and add the new one.
3. Uninstall the old "VolumeWidget". Both will appear in your app list until you do.

## Requirements
- Android 7.0 (API 24) or higher.

## License
VolumeWidget is free software licensed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`) — see [LICENSE](LICENSE) for the full text. You're free to use, study, share, and modify it; derivative works must stay under the same license.
