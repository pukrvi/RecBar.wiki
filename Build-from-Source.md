# Build from Source

## Requirements

- macOS 15 or later (built and tested on macOS 27.0.1)
- Apple Silicon
- Command Line Tools. Full Xcode is not required.

Install the tools if needed:

```bash
xcode-select --install
```

## Build the app

```bash
git clone git@github.com:pukrvi/RecBar.git
cd RecBar
./scripts/build_app.sh
```

The script:

1. builds the release binary with `swift build -c release --product RecBar`;
2. assembles `dist/RecBar.app` with `Resources/Info.plist` and the menu-bar SVGs;
3. signs the app ad-hoc with a stable designated requirement;
4. prints the requirement so you can confirm it.

Output: `dist/RecBar.app`.

## Install locally

```bash
./scripts/install.sh
```

Or drag `dist/RecBar.app` into `/Applications` yourself.

The stable requirement is:

```
designated => identifier "app.recbar.recorder"
```

That keeps the Screen Recording grant across rebuilds. Do not re-sign the app with a different identity, or macOS will treat it as a new app and ask again.

## Build the DMG

```bash
./scripts/make_dmg.sh
```

Output:

- `dist/RecBar.dmg`
- `dist/RecBar.dmg.sha256`

Normal builds use the committed `Resources/DMG.DS_Store` and never open Finder. If you change the background or icon layout, regenerate that file once on a Mac with a GUI:

```bash
defaults write com.apple.finder AppleShowAllFiles -bool true
killall Finder
./scripts/make_dmg.sh --restyle
defaults write com.apple.finder AppleShowAllFiles -bool false
killall Finder
```

`--restyle` needs hidden files visible so Finder can position `.background` and `.VolumeIcon.icns` off-screen. The volume name is always `RecBar`, because the baked `.DS_Store` resolves its background picture relative to that name.

## Headless self-tests

No screen, microphone, or camera permission needed:

```bash
.build/release/RecBar --selftest
.build/release/RecBar --selftest-recovery
```

`--selftest` generates four seconds of synthetic video plus three independent audio sources (system audio and two microphones), writes one-second segments for screen, camera, and every audio track, merges them, and asserts the exact track layout:

```
SELFTEST segments: screen=4 camera=4 systemAudio=4 mic=4 mic2=4
SELFTEST merged screen: duration=4.00s tracks=v1/a3 bytes=427919
SELFTEST merged camera: duration=4.00s tracks=v1/a2 bytes=300913
SELFTEST standalone audio system: duration=4.00s tracks=1 bytes=106456 path=system.m4a
SELFTEST standalone audio mic-test: duration=4.00s tracks=1 bytes=121822 path=mic-test.m4a
SELFTEST standalone audio mic-test-2: duration=4.00s tracks=1 bytes=128188 path=mic-test-2.m4a
SELFTEST PASS
```

`--selftest-recovery` writes three segments per track, records only the first two in the manifest (simulating a crash between the atomic rename and the manifest write), adds stale partial files, then scans and recovers the session:

```
SELFTEST-RECOVERY scan: screen=3 camera=3 audioTracks=2
SELFTEST-RECOVERY merged screen: duration=3.00s tracks=v1/a2 bytes=102352
SELFTEST-RECOVERY merged camera: duration=3.00s tracks=v1/a1 bytes=44284
SELFTEST-RECOVERY PASS
```

## Project layout

```
Sources/
├── RecBar/
│   ├── AppDelegate.swift          # app lifecycle, main menu, --show-panel
│   ├── PanelView.swift            # SwiftUI panel and tile menus
│   ├── PanelModel.swift           # observable snapshot, actions, hover state
│   ├── StatusMenuController.swift # NSStatusItem, popover, dismissal
│   ├── PermissionAlerts.swift
│   └── SelfTest.swift
└── RecBarCore/
    ├── RecorderController.swift
    ├── ScreenCaptureEngine.swift
    ├── AudioCaptureEngine.swift
    ├── CameraCaptureEngine.swift
    ├── SegmentWriter.swift
    ├── AudioTrackWriter.swift
    ├── ManifestStore.swift
    ├── MergeService.swift
    ├── RecoveryService.swift
    ├── SettingsStore.swift
    └── Models.swift
Resources/
├── Info.plist
├── MenuBar/                       # white and black SVG variants
├── DMG.DS_Store
└── IconSources/
scripts/
├── build_app.sh
├── install.sh
└── make_dmg.sh
```

## Notes

- The panel uses `PanelModel` (`@Published`) instead of SwiftUI `@State` because the project builds with Command Line Tools only, which does not ship the `SwiftUIMacros` plugin.
- `--show-panel` opens the panel at launch. It is a diagnostic hook for automated layout screenshots.
- The app is an accessory app (`LSUIElement`), so there is no Dock icon.

## Related pages

- [[Architecture]]
- [[Contributing]]
- [[Installation]]
