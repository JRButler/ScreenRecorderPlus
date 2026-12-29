<img src="icon.png" width="128" alt="ScreenRecorderPlus icon">

# ScreenRecorderPlus

A small menu bar screen recorder for macOS that records **system audio**.

The Mac's built-in recorder only hears the microphone. Capturing what the Mac
itself is playing usually means installing a virtual audio driver and rewiring
your sound settings. ScreenRecorderPlus just records it.

> **The first public download, version 1.2, is on its way.** Until it appears
> under [Releases](../../releases), there is nothing to install yet.

## What it does

| | |
|---|---|
| **Capture** | A whole display, a single window, or a region you drag out. A window records cleanly even with others on top of it. |
| **Audio** | System audio, system audio plus a microphone (on separate tracks), a microphone alone, or none. |
| **Video** | H.264, HEVC, ProRes 422, 422 HQ and 422 LT, at 30, 60 or 120 fps. |
| **HDR** | HEVC HDR and ProRes 422 HDR: 10-bit HDR10, for an HDR display. |
| **Resolution** | Native, or capped at 4K, 1080p, 720p or 480p. It never scales up. |
| **GIF** | A window or region straight to an animated GIF, up to 800 pixels and 15 seconds. |

Everything is in one menu, behind the circle in the menu bar:

<img src="menu.png" width="253" alt="The ScreenRecorderPlus menu: Start Recording, Capture, Output, Resolution, Audio, Video Codec, Audio Codec, Frame Rate, Show Cursor, Reveal Last Recording, Preferences and Quit">

Press **⌘⇧R** from any app to start and stop. Your choices are remembered, so
most of the time that is all you need. **Output** switches between a movie and a
GIF, and **Reveal Last Recording** shows the newest file in Finder.

It doesn't edit, stream or upload, and it has no webcam overlay. Press record,
get a file.

## Requirements

- **macOS 15 or later.**
- HDR recording needs **macOS 26 or later** and Apple Silicon.
- It is built for both Apple Silicon and Intel, but has only been tested on
  Apple Silicon.

## Install

1. Download `ScreenRecorderPlus.zip` from [Releases](../../releases/latest).
2. Unzip it and drag **ScreenRecorderPlus.app** to your Applications folder.
3. Open it. There is no Dock icon: look for the circle in the menu bar.

The app is signed with a Developer ID and notarised by Apple, so it opens
without a security warning.

**To update,** quit the app, download the new version and replace the old one.
Your settings carry over. **Preferences → Check for Updates…** opens this
page's latest release, and shows the version you have next to it.

### Permissions

- **Screen & System Audio Recording.** macOS asks the first time you record. Turn
  it on in System Settings → Privacy & Security, then reopen the app. macOS asks
  you to confirm it again from time to time; that is Apple's rule for every
  screen recorder.
- **Microphone.** Only if you choose a microphone.
- **Notifications.** Optional, for the message when a recording is saved.

## Privacy

ScreenRecorderPlus makes no network connections. It has no accounts, analytics
or crash reporting, and your recordings stay on your Mac, in
`Movies/ScreenRecorderPlus` unless you choose another folder. Check for Updates
opens a web page in your browser; the app itself never goes online.

---

This repository holds the downloads. The source code isn't published.

© 2026 J Butler. Not affiliated with or endorsed by Apple.
