# F-Droid RFP — ready-to-paste issue body

File at: https://gitlab.com/fdroid/rfp/-/issues/new
Suggested title: **Volume Widget**

(If the chosen template has its own fields, map the values below into them.)

---

### App information

- **Name:** Volume Widget
- **Package ID:** `io.github.kawishkamd.volumewidget`
- **Summary:** A clean, open-source home-screen widget for quick volume control
- **Description:** Volume Widget is a clean, open-source home-screen widget for controlling your device volume — a trustworthy replacement when your phone's physical volume buttons are broken or unreliable. One permission (VIBRATE), no internet access, no analytics, no trackers, no background services.
- **License:** GPL-3.0-or-later
- **Source code:** https://github.com/kawishkamd/VolumeWidget
- **Issue tracker:** https://github.com/kawishkamd/VolumeWidget/issues
- **Changelog:** https://github.com/kawishkamd/VolumeWidget/releases
- **Categories:** System
- **Latest version:** 2.2 (versionCode 4) — tagged `v2.2`, signed APK on GitHub Releases
- **Build:** Gradle, `subdir: app`, no product flavors
- **Fastlane metadata:** included in the repo at `fastlane/metadata/android/en-US/` (short + full description, screenshot)

### Checklist

- [x] FOSS license (GPL-3.0-or-later), SPDX-identified
- [x] Source publicly available on GitHub
- [x] No trackers, ads, or proprietary dependencies
- [x] Release tag matches versionName (`v2.2`)
- [x] I am the app's developer

---

**Faster alternative:** instead of an RFP issue, open a merge request against
https://gitlab.com/fdroid/fdroiddata adding `metadata/io.github.kawishkamd.volumewidget.yml`
(use `fdroid/metadata-draft.yml` from this repo as the starting point).
