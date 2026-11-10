# RecBar

**A fast, native macOS menu-bar screen recorder with real multi-track audio and crash-safe output.**

RecBar records your screen with hardware-encoded HEVC and writes every audio source to its own track: the Mac's system audio plus each selected microphone. The webcam is captured as a separate file with microphones only. Everything is written progressively in 30-second crash-safe segments and merged losslessly when you stop, so a crash never costs more than the segment in progress.

No OBS. No cloud. No giant QuickTime capture file.

## Download

**[Download RecBar 0.1.1](https://github.com/pukrvi/RecBar/releases/latest/download/RecBar.dmg)** — macOS 15 or later, Apple Silicon.

1. Open the downloaded `RecBar.dmg`.
2. Drag **RecBar** onto the **Applications** folder.
3. Right-click **RecBar** in Applications and choose **Open** the first time. The build is ad-hoc signed, not notarized.
4. Grant **Screen Recording**, then click **Relaunch RecBar**.

See [[Installation]] for the full walkthrough, including the Gatekeeper step.

## Screenshots

![RecBar panel](https://raw.githubusercontent.com/pukrvi/RecBar/main/docs/menu.png)

![Audio tile menu: system audio plus any number of microphones](https://raw.githubusercontent.com/pukrvi/RecBar/main/docs/audio-menu.png)

![Live recording timer in the menu bar](https://raw.githubusercontent.com/pukrvi/RecBar/main/docs/menubar-recording.png)

## At a glance

| | |
|---|---|
| Screen | HEVC hardware. Compact 1080p30, Balanced Native 30, or Crisp Native 60 |
| System audio | AAC-LC 48 kHz stereo, its own track |
| Microphones | One AAC-LC 48 kHz mono track per selected microphone |
| Webcam | Separate HEVC 720p30 file, microphones only, never system audio |
| Output | `~/Movies/RecBar/<timestamp>/` |
| Safety | 30-second crash-safe segments, lossless merge, recovery on next launch |
| UI | Native menu-bar item and a SwiftUI control panel |

## Documentation

- [[Installation]]
- [[User Guide]]
- [[Audio Routing]]
- [[Output Files]]
- [[Crash Safety and Recovery]]
- [[Troubleshooting]]
- [[FAQ]]
- [[Build from Source]]
- [[Architecture]]
- [[Privacy]]
- [[Contributing]]

## License

RecBar is released under the [MIT License](https://github.com/pukrvi/RecBar/blob/main/LICENSE). Copyright © 2026 Puneet Vishnawat.
