# Output Files

Every session is a folder under `~/Movies/RecBar/`, named with the local start time:

```
2026-11-10_08-26-16/
├── recording.mp4                       # screen + system audio + every microphone
├── camera.mp4                          # webcam + every microphone (no system audio)
├── audio/
│   ├── system.m4a                      # standalone backup, stereo
│   └── mic-macbook-pro-microphone.m4a  # standalone backup, mono
├── manifest.json                       # settings, tracks, segments, status, notes
└── segments/                           # only when "Keep segment files" is on
    ├── screen-00001.mp4                # video-only crash-safe chunks
    ├── camera-00001.mp4
    └── audio/segments/
        ├── system-00001.m4a
        └── mic-macbook-pro-microphone-00001.m4a
```

The folder name uses the moment you pressed **Start Recording**, not the moment the merge finished.

## Files

### `recording.mp4`

The main deliverable. It contains:

- one HEVC video track;
- system audio as a stereo AAC track, if enabled;
- one mono AAC track per selected microphone.

If you selected no audio sources, the file still plays; it just has no audio tracks.

### `camera.mp4`

Written only when **Camera → Record Camera** is on. It contains:

- one HEVC video track at 1280×720 and 30 fps, mirrored;
- one mono AAC track per selected microphone;
- never system audio.

### `audio/system.m4a`

A standalone stereo AAC-LC backup of the system audio. Useful for checking whether a silent recording is a system-audio problem or a merge problem.

### `audio/mic-<name>.m4a`

A standalone mono AAC-LC backup per microphone. The name is derived from the device name, lowercased and hyphenated.

### `manifest.json`

The session's source of truth. It records:

- the settings used for the session;
- the display, camera, and microphones;
- the segment list for every source;
- the session status (`recording`, `completed`, `failed`, `recovered`);
- track identifiers and file names;
- recovery notes, including any segment lost in a crash.

RecBar rewrites the manifest atomically and fsyncs it after every segment rotation. Recovery unions the manifest's segment list with the files actually on disk, so a crash between a rename and a manifest write does not lose the segment.

### `segments/`

Only kept when **Keep segment files** is on. It contains the per-source chunks that were merged into the final files:

- `screen-00001.mp4`, `screen-00002.mp4`, …
- `camera-00001.mp4`, …
- `audio/segments/system-00001.m4a`, …
- `audio/segments/mic-<name>-00001.m4a`, …

The chunks are valid, playable files. You can use them directly if a merge failed, or delete them after verifying the final output.

## Track layout

| File | Video | Audio tracks |
|---|---|---|
| `recording.mp4` | HEVC, preset resolution and frame rate | System audio (stereo) + one track per microphone (mono) |
| `camera.mp4` | HEVC 1280×720, 30 fps | One track per microphone (mono) |
| `audio/system.m4a` | — | System audio, stereo |
| `audio/mic-<name>.m4a` | — | One microphone, mono |

Track order is stable: system audio first, then microphones in selection order.

## Size

One hour in the default Compact preset:

| Source | Codec | Bitrate | Size per hour |
|---|---|---|---|
| Screen | HEVC hardware | 3.2 Mbps | ~1.4 GB |
| System audio | AAC-LC 48 kHz stereo | 256 kbps | ~115 MB |
| Each microphone | AAC-LC 48 kHz mono | 256 kbps | ~115 MB |
| Webcam (optional) | HEVC 720p30 | 2 Mbps | ~0.9 GB |

A one-hour screen recording with voiceover and system audio is about **1.6 GB**. Balanced and Crisp record at native resolution and frame rate, so they are larger.

## Working with the files

- **QuickTime Player** plays the files and lets you inspect audio tracks with **Window → Show Movie Inspector** or by opening the Audio tab.
- **Final Cut Pro, Premiere Pro, and DaVinci Resolve** expose each track separately. Assign them to separate lanes or channels.
- **ffmpeg** can list the tracks:

```bash
ffprobe -v error -show_entries stream=index,codec_type,codec_name,channels -of compact recording.mp4
```

## Related pages

- [[Audio Routing]]
- [[Crash Safety and Recovery]]
- [[User Guide]]
