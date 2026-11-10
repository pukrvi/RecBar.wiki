# Audio Routing

RecBar records every audio source separately and keeps those sources separate in the final files. There is no downmix unless you make one in an editor.

![Audio tile menu](https://raw.githubusercontent.com/pukrvi/RecBar/main/docs/audio-menu.png)

## Sources

### System audio

**Audio → Record System Audio** captures what the Mac is playing. It is written as a stereo AAC-LC track at 48 kHz.

System audio is captured through ScreenCaptureKit. DRM-protected playback may be silent; that is a macOS limitation, not a RecBar setting.

You can also toggle it from the **System Audio** option tile in the panel.

### Microphones

**Audio → Microphones** is a multi-select list. Every checked input gets:

- its own capture session;
- its own crash-safe AAC segment chain;
- its own mono track in `recording.mp4` and `camera.mp4`;
- its own standalone backup at `audio/mic-<name>.m4a`.

Select the built-in mic, a USB mic, or both. There is no fixed limit beyond what the Mac can capture.

**System Default Microphone** records whichever input macOS currently considers default. It is a moving target: if you change the default input in System Settings, the next recording follows the new default.

**Select All Microphones** checks every connected input at once, useful for backup tracks.

**Refresh Devices** re-scans after plugging in a USB interface or connecting a Bluetooth headset.

## Track layout

| File | Audio tracks |
|---|---|
| `recording.mp4` | System audio (stereo) + one mono track per microphone |
| `camera.mp4` | One mono track per microphone, never system audio |
| `audio/system.m4a` | System audio only, stereo |
| `audio/mic-<name>.m4a` | One microphone only, mono |

Track order is stable: system audio first, then microphones in selection order.

Track identifiers are `system` and `mic-<slug>`, so an editor or script can address a source without guessing. The manifest records the exact mapping.

## Why the camera file has no system audio

The camera file is meant to be a clean talking-head track. Putting music, notifications, or a video call's other participants into it would make it harder to edit. The screen file already carries system audio plus every microphone, so nothing is lost.

## Failure handling

RecBar is deliberately forgiving:

- If system audio cannot start, the screen and microphones keep recording and the panel shows a notice.
- If a microphone disappears mid-recording, its chain is finalized with what it captured; the other sources continue.
- If the camera disappears, the camera file is finalized; the screen recording continues.

A failed optional source never fails the whole session.

## Recommended setups

**Tutorial or demo with voiceover**

- System audio on
- Built-in microphone or a USB microphone selected
- Camera off

**Talking head plus screen**

- System audio on
- One microphone selected
- Camera on

**Two-person podcast with screen**

- System audio off unless you need it
- Two microphones selected, one per person
- Camera on for a separate video track

**Maximum backup**

- System audio on
- Select All Microphones
- Keep segment files on until you have verified the merge

Each additional microphone adds about 115 MB per hour at the default audio bitrate.

## Related pages

- [[User Guide]]
- [[Output Files]]
- [[Troubleshooting]]
