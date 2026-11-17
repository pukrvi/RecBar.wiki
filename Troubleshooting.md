# Troubleshooting

## The app will not open

**"Apple cannot check RecBar for malicious software"** or **"RecBar cannot be opened because the developer cannot be verified."**

The build is ad-hoc signed, not notarized. This is expected.

1. Open **Applications** in Finder.
2. **Right-click RecBar** and choose **Open**.
3. Click **Open** again in the confirmation dialog.

If macOS does not offer the right-click option:

1. Try to open RecBar once and let macOS block it.
2. Open **System Settings → Privacy & Security**.
3. Scroll to the security section and click **Open Anyway**.
4. Confirm with your password or Touch ID.
5. Click **Open** in the warning that reappears.

Apple's official instructions: [Safely open apps on your Mac](https://support.apple.com/en-us/102445).

Do not disable Gatekeeper globally. See [[Installation]] for the full walkthrough.

## The app says it is damaged

Download the DMG again and verify the SHA-256 against the release page. If the checksum matches, follow the first-launch steps above. Do not use third-party "fix" tools or disable Gatekeeper.

## The menu-bar icon is missing

RecBar is an accessory app (`LSUIElement`), so it has no Dock icon. Look in the menu bar. If it is not there:

1. Quit any old copy from Activity Monitor.
2. Reopen `/Applications/RecBar.app`.
3. If the menu bar is full, macOS may hide items. Remove another status item or use a menu-bar manager.

## The panel will not close

Click anywhere outside the panel, click the menu-bar icon again, or press `Esc` if a tile menu is open. RecBar also closes the panel when it loses focus.

If the panel is stuck, click **Relaunch** in its footer.

## Permission alert even though Screen Recording is on

macOS only applies a new Screen Recording grant to a process started after the grant. Click **Relaunch RecBar** in the alert, or quit and reopen the app. See [[Installation]].

## Screen Recording keeps asking after every rebuild

A default ad-hoc signature changes its cdhash on every build, so macOS treats each build as a new app. RecBar signs with a stable designated requirement:

```
designated => identifier "app.recbar.recorder"
```

If you build from source, use `./scripts/build_app.sh`; it applies that requirement. Do not re-sign the app with a different identity.

## A microphone is not listed

1. Connect the microphone.
2. Open the panel, click **Audio**, then **Refresh Devices**.
3. Check **System Settings → Privacy & Security → Microphone** and make sure RecBar is enabled.
4. USB audio devices sometimes take a second to appear after plugging in.

## The microphone track is silent

- Check the input level in **System Settings → Sound → Input**.
- Make sure the right device is selected in the Audio tile.
- Open `audio/mic-<name>.m4a` and check whether the standalone backup has audio. If it does, the merge is the problem; if it does not, the capture is.

## System audio is silent

- Confirm **Audio → Record System Audio** is checked, or the **System Audio** option tile is on.
- Check the Mac's output device and volume.
- DRM-protected playback may be silent. That is a macOS limitation.
- Open `audio/system.m4a` to inspect the system-audio track directly.

## The camera file is missing

- Turn on **Camera → Record Camera**.
- Grant Camera permission in **System Settings → Privacy & Security → Camera**.
- If the camera is in use by another app, macOS may not let RecBar open it. Quit the other app and start a new recording.

## The recording is a whole display, not one window

RecBar records displays, not windows. Use the **Display** tile to choose a monitor. For a single window, record the display and crop in an editor, or use a window-only recorder.

## The panel moved when I stopped recording

The menu-bar item shrinks when the timer disappears, and the popover follows the item. This is cosmetic. If it bothers you, close the panel before stopping.

## The recording stopped by itself

RecBar watches free disk space. It warns below 15 GB and stops and saves automatically below 5 GB. Free space and start a new recording.

## Merge failed

The segments are kept and the manifest is marked `failed`. Use the recovery banner on the next launch, or open `segments/` and merge manually. See [[Crash Safety and Recovery]].

## The timer in the menu bar does not update

The timer updates once per second while recording. If it is frozen, the app may be busy merging or the process may have been suspended. Open the panel; if the state is stuck, click **Relaunch**.

## Where are my settings?

`~/Library/Application Support/RecBar/settings.json`. Deleting it resets RecBar to defaults on the next launch.

## Where are my recordings?

`~/Movies/RecBar/`. Click **Folder** in the panel to open it.

## How do I report a bug?

Open an issue at [github.com/pukrvi/RecBar/issues](https://github.com/pukrvi/RecBar/issues) with:

- macOS version and Mac model;
- RecBar version from the panel footer;
- the steps to reproduce;
- the relevant part of `manifest.json`, with any private paths removed.

## Related pages

- [[FAQ]]
- [[Installation]]
- [[Crash Safety and Recovery]]
