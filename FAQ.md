# FAQ

### Is RecBar free?

Yes. RecBar is open source under the MIT License. There is no paid tier, no account, and no telemetry.

### Does RecBar upload anything?

No. RecBar has no network code. Recordings stay on your Mac under `~/Movies/RecBar/`. See [[Privacy]].

### Does it record system audio?

Yes. Turn on **Audio → Record System Audio** or the **System Audio** option tile. System audio is a separate stereo track.

### Can it record multiple microphones at once?

Yes. **Audio → Microphones** is a multi-select list. Each selected input gets its own track and its own standalone backup. See [[Audio Routing]].

### Does the camera file include system audio?

No. The camera file contains the microphones only. The screen file contains system audio plus every microphone.

### Can I record one window instead of the whole screen?

Not currently. RecBar records a display. Use the **Display** tile to choose which one.

### Where are the files?

`~/Movies/RecBar/<timestamp>/`. Each session has `recording.mp4`, optional `camera.mp4`, standalone `audio/*.m4a` backups, and `manifest.json`. See [[Output Files]].

### What happens if the app crashes?

The recording is written in 30-second crash-safe segments. A crash loses at most the current segment per source. On the next launch, the panel shows a recovery banner. See [[Crash Safety and Recovery]].

### Can I pause a recording?

Yes. Use the **Pause** button in the panel or `⌃⌥⌘P`. Pausing stops capture entirely, so it uses no screen, camera, or microphone CPU. Resume with the same shortcut or the **Resume** button.

### Does the timer keep running while paused?

The menu-bar timer shows the elapsed recording time and stops advancing while paused. The panel shows the paused state.

### Why does the menu-bar icon get wider while recording?

It expands to show the live timer. When idle it shrinks back to the same compact width as the other menu-bar items.

### Why does macOS show a screen-recording indicator?

That is a system privacy indicator. It appears whenever an app captures the screen, including RecBar. It is not part of RecBar and cannot be disabled by the app.

### Why is the first launch blocked?

The build is ad-hoc signed, not notarized. macOS cannot verify it, so it blocks the first launch.

1. Open **Applications** in Finder.
2. **Right-click RecBar** and choose **Open**.
3. Click **Open** again.

If macOS does not offer the right-click option, use **System Settings → Privacy & Security → Open Anyway**. Apple's official instructions: [Safely open apps on your Mac](https://support.apple.com/en-us/102445). See [[Installation]] for the full walkthrough.

### How do I update RecBar?

1. Quit RecBar (`⌘Q`).
2. Download the new DMG.
3. Open it and drag **RecBar** onto **Applications**.
4. Choose **Replace** when macOS asks.

Settings and recordings are not touched. They live in `~/Library/Application Support/RecBar/` and `~/Movies/RecBar/`.

### Does it work on Intel Macs?

The published build targets Apple Silicon. The source may build for Intel, but it is not tested or shipped that way.

### Does it work on macOS 14?

The published build requires macOS 15 or later.

### Can I use the recordings in Final Cut, Premiere, or Resolve?

Yes. The files are standard MP4/M4A with separate audio tracks. Your editor should expose each track. See [[Output Files]].

### How large is a recording?

About 1.6 GB per hour for screen + voiceover + system audio in the Compact preset. Balanced is about 4 GB per hour and Crisp about 9 GB per hour, before audio.

### Can I keep the segment files?

Yes. Turn on **Keep segment files** before recording. The merged files and the chunks will both be kept.

### How do I uninstall it?

Quit RecBar, drag it from Applications to the Trash, and optionally delete `~/Library/Application Support/RecBar` and `~/Movies/RecBar`.

### Can I contribute?

Yes. See [[Contributing]].
