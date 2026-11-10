# Installation

## Requirements

- macOS 15 or later
- An Apple Silicon Mac
- Screen Recording permission for RecBar
- Microphone and Camera permission only if you record them

## Install from the DMG

1. Download **[RecBar.dmg](https://github.com/pukrvi/RecBar/releases/latest/download/RecBar.dmg)**.
2. Open the downloaded disk image.
3. Drag **RecBar** onto the **Applications** folder.
4. Eject the disk image.
5. Open **Applications → RecBar**. RecBar appears in the menu bar, not the Dock.

Each release also publishes `RecBar.dmg.sha256`. To verify the download:

```bash
shasum -a 256 ~/Downloads/RecBar.dmg
```

Compare the result with the checksum on the release page.

## First launch and Gatekeeper

The published build is **ad-hoc signed, not notarized**. macOS blocks the first launch and says it cannot verify the app. This is expected.

1. Open **Applications** in Finder.
2. **Right-click RecBar** and choose **Open**.
3. Click **Open** again in the confirmation dialog.

If macOS does not offer the right-click option:

1. Try to open RecBar once and let macOS block it.
2. Open **System Settings → Privacy & Security**.
3. Scroll to the security section and click **Open Anyway**.
4. Confirm with your password or Touch ID.

Keep RecBar in `/Applications`. Moving it later can make macOS ask for Screen Recording permission again.

A Developer ID certificate and notarization would remove this step. The current release does not have one.

## Permissions

### Screen Recording

RecBar needs Screen Recording to capture the display and system audio.

1. The first launch asks for Screen Recording.
2. Grant it in **System Settings → Privacy & Security → Screen Recording**.
3. Click **Relaunch RecBar** in the alert, or quit and reopen the app.

macOS only applies a new Screen Recording grant to a process started after the grant, which is why RecBar asks you to relaunch. After the grant is in place, rebuilds and relaunches keep it because RecBar uses a stable designated requirement:

```
designated => identifier "app.recbar.recorder"
```

### Microphone

macOS asks the first time you start a recording with a microphone selected. Grant access to include voice. If you deny it, RecBar still records the screen and shows a notice.

### Camera

macOS asks the first time you record the webcam. Grant access to write the separate `camera.mp4`. The camera is optional and can be turned off in the panel.

## Upgrading

1. Download the new DMG.
2. Open it and drag **RecBar** onto **Applications**.
3. Choose **Replace** when macOS asks.

Settings and recordings are not touched. They live outside the app bundle:

- Settings: `~/Library/Application Support/RecBar/settings.json`
- Recordings: `~/Movies/RecBar/`

## Uninstall

1. Open the panel and click **Quit** (`⌘Q`).
2. Drag **RecBar.app** from Applications to the Trash.
3. Optional: delete `~/Library/Application Support/RecBar` to remove settings.
4. Optional: delete `~/Movies/RecBar` to remove recordings.

## Related pages

- [[User Guide]]
- [[Troubleshooting]]
- [[Build from Source]]
