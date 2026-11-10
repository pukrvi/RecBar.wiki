# User Guide

RecBar lives in the menu bar. Click the record icon to open the control panel.

![RecBar panel](https://raw.githubusercontent.com/pukrvi/RecBar/main/docs/menu.png)

## The panel

### Status header

The header shows the RecBar icon, the free space on the recording volume, and a state badge:

| Badge | Meaning |
|---|---|
| **READY** | Idle and ready to record |
| **REC** | Recording, with a live timer |
| **PAUSED** | Paused, with the elapsed time |
| **SAVING / JOINING** | Finalizing segments or merging tracks |
| **RECOVERING** | Rebuilding an interrupted session |

### Primary control

- **Start Recording** — starts capture and closes the panel immediately.
- While recording, the row becomes **Stop** and **Pause**.
- While paused, it becomes **Stop** and **Resume**.
- While starting, stopping, merging, or recovering, a progress bar replaces the buttons.

### Capture tiles

Each tile opens a native macOS menu at the pointer.

**Audio**

- **Record System Audio** — captures what the Mac is playing as a stereo track.
- **System Default Microphone** — records whichever input macOS currently considers default.
- **Microphones** — a multi-select list. Select one, several, or all; each selected input gets its own track.
- **Select All Microphones** — selects every connected input.
- **Refresh Devices** — re-scans after plugging in a USB interface.

See [[Audio Routing]] for the full model.

**Camera**

- **Record Camera** — turns the separate webcam file on or off.
- **System Default Camera** — uses whichever camera macOS selects.
- **Cameras** — choose a specific camera.
- **Refresh Devices** — re-scans after connecting a camera.

The camera file is 1280×720 at 30 fps and contains the microphones only, never system audio.

**Display**

- **Main Display** — follows the main display.
- **Displays** — choose a specific monitor, with its resolution shown.
- **Refresh Displays** — re-scans after connecting or rearranging monitors.

RecBar records a whole display, not a single window.

**Quality**

| Preset | Resolution and frame rate | Approximate size per hour |
|---|---|---|
| **Compact** | 1080p30 | ~1.5 GB |
| **Balanced** | Native resolution, 30 fps | ~4 GB |
| **Crisp** | Native resolution, 60 fps | ~9 GB |

The screen is always HEVC hardware-encoded.

### Options

- **System Audio** — same toggle as Audio → Record System Audio.
- **Cursor** — includes the pointer in the screen recording.
- **At Login** — launches RecBar when you log in.
- **Keep segment files** — keeps the per-source crash-safe chunks after a successful merge. Off by default.

### Quick actions

- **Folder** — opens `~/Movies/RecBar/`.
- **Last** — plays the most recent `recording.mp4`.
- **Reveal** — shows the most recent recording in Finder.

**Last** and **Reveal** are disabled until a recording exists.

### Footer

- **Copy Path** — copies the most recent recording's path. Disabled until a recording exists.
- **About** — opens the standard About panel.
- **Relaunch** — quits and reopens RecBar. Useful after changing permissions.
- **Quit** (`⌘Q`) — stops any recording safely and exits.

### Recovery banner

If RecBar finds an interrupted session, an amber banner appears above the footer:

> **1 interrupted recording** — Rebuild playable files from the saved segments

Click **Recover** to merge the saved segments. See [[Crash Safety and Recovery]].

## Menu-bar behavior

- **Idle** — the status item is a compact record icon, the same width as the other menu-bar items.
- **Recording** — the item expands to show the live timer, e.g. `00:42`. When idle it shrinks back.
- **Merging** — the item shows a percentage while tracks are joined.
- **Contrast** — the artwork and timer are explicitly white on a dark menu bar and black on a light one, so they stay readable on translucent or coloured bars.
- **Stability** — opening the panel does not move the icon or change its width.

The macOS screen-recording indicator may appear next to RecBar while recording. That is a system privacy indicator, not part of RecBar.

## Closing the panel

The panel closes when:

- you click **Start Recording**;
- you click anywhere outside the panel, including the desktop and other menu-bar items;
- RecBar loses focus.

Press the menu-bar icon again to close it manually.

## Hover feedback

Every tile, option, quick action, and footer button responds to the pointer with a subtle zoom, a brighter shade, and an accent border in its own colour.

## Keyboard shortcuts

| Action | Shortcut |
|---|---|
| Start or stop recording | `⌃⌥⌘R` |
| Pause or resume | `⌃⌥⌘P` |
| Quit RecBar | `⌘Q` |

The shortcuts work while the panel is closed and while another app is focused.

Pausing stops capture entirely, so a paused recording uses no screen, camera, or microphone CPU.

## First recording

1. Click the menu-bar icon.
2. Click the **Audio** tile and enable system audio or select microphones.
3. Optionally turn on **Camera** and choose a display and quality.
4. Click **Start Recording**. Grant Microphone or Camera access if macOS asks.
5. Click the icon again to check the timer, then click **Stop**.

The session appears in `~/Movies/RecBar/`. See [[Output Files]].

## Related pages

- [[Audio Routing]]
- [[Output Files]]
- [[Crash Safety and Recovery]]
- [[Troubleshooting]]
