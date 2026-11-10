# Architecture

RecBar is a small Swift package with two targets: `RecBar` (the app and UI) and `RecBarCore` (capture, writing, merging, recovery, settings).

## Data flow

```
ScreenCaptureKit (video) ──> SegmentWriter(screen) ──────┐
ScreenCaptureKit (audio) ──> AudioTrackWriter(system) ───┤
AVCapture microphone 1 ────> AudioTrackWriter(mic-1) ────┼─> ManifestStore (atomic JSON)
AVCapture microphone N ────> AudioTrackWriter(mic-N) ────┤
AVCapture camera ──────────> SegmentWriter(camera) ──────┘
                                                          └─> MergeService (multi-track passthrough)
```

Each source owns a writer and a chain of short files. `RecorderController` coordinates start, pause, resume, stop, and rotation so all writers switch segments at the same logical instant.

## Components

### `RecorderController`

The session state machine:

- start, pause, resume, stop;
- synchronized segment rotation;
- disk-space guard (warn below 15 GB, stop and save below 5 GB);
- exposes state, elapsed time, merge progress, and errors to the UI.

### `ScreenCaptureEngine`

ScreenCaptureKit display capture plus a separate system-audio stream. Requests Screen Recording permission at most once per install and exposes the stable permission flow.

### `AudioCaptureEngine`

One `AVCaptureSession` per selected microphone. Writes through its own `AudioTrackWriter`, so microphones never share a file or a track.

### `CameraCaptureEngine`

`AVCaptureSession` webcam capture, mirrored, 1280×720 at 30 fps. Writes a video-only chain; the merge adds the microphone tracks.

### `SegmentWriter`

Video-only HEVC segments with controller-driven rotation. Each segment is finished, fsync'd, renamed atomically, and followed by a directory fsync.

### `AudioTrackWriter`

One crash-safe AAC segment chain per audio source. Same rotation and fsync rules as `SegmentWriter`.

### `ManifestStore`

Thread-safe, atomic, fsync'd session manifest. Records settings, sources, segments, status, and recovery notes.

### `MergeService`

`AVMutableComposition` plus a passthrough export. Composes the multi-track screen file, the camera file, and standalone audio backups. Falls back to an `ffmpeg` stream copy when needed.

### `RecoveryService`

Scans interrupted sessions, unions the manifest with the files on disk, and rebuilds every track with passthrough export.

### UI

- `StatusMenuController` owns the `NSStatusItem` and the `NSPopover`.
- `PanelView` is the SwiftUI layout.
- `PanelModel` holds the observable snapshot, performs actions, and tracks hover state.
- `AppDelegate` installs a minimal main menu and handles `--show-panel`.

## Design decisions

### Menu-bar item width

The status item uses variable length. It is icon-sized when idle and expands only to show the live timer. A fixed width was tried and rejected: it reserved a permanent gap next to the other menu-bar icons.

Opening the panel does not change the item width, so the icon stays put. The popover is transient and is also dismissed by a global mouse monitor and a resign-active observer, which covers clicks on the desktop and other menu-bar items.

### Why an `NSPopover` instead of an `NSMenu`

The panel needs a grid, dynamic primary controls, a recovery banner, and per-tile native menus. A plain `NSMenu` cannot express that layout. `NSPopover` hosts SwiftUI for the layout while each capture tile still pops up a real `NSMenu` at the pointer for familiar macOS behavior.

### Why `PanelModel` instead of `@State`

The project builds with Command Line Tools only. That toolchain does not ship the `SwiftUIMacros` plugin, so `@State` fails with:

```
external macro implementation type 'SwiftUIMacros.StateMacro' could not be found
```

`PanelModel` is an `ObservableObject` with `@Published` properties, which works with the same toolchain.

### Why explicit white and black menu-bar artwork

Template images and tinted titles can be tinted into a dark translucent or coloured menu bar. RecBar ships white and black SVG variants for every state and picks one from the status item's effective appearance. The timer uses an attributed title with the same explicit colour.

### Why 30-second segments

The segment length balances crash loss against rotation overhead. A hard crash loses at most the current segment per source, and the finalized segments are valid files. The length is configurable in `RecorderSettings.segmentSeconds`.

### Why separate audio tracks

A single mixed track cannot be fixed in an editor. Separate tracks let you mute a room mic, replace system audio, or sync a microphone after the fact. The standalone `audio/*.m4a` backups make it possible to inspect a source without opening the merged file.

## Related pages

- [[Build from Source]]
- [[Crash Safety and Recovery]]
- [[Output Files]]
