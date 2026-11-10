# Crash Safety and Recovery

RecBar is designed so a crash, a force quit, or a power loss cannot destroy a whole recording. The worst case is the current 30-second segment per source.

## How it works

Every source writes its own chain of short files:

1. `AVAssetWriter` writes to `<name>.partial.mp4` for video or `<name>.partial.m4a` for audio.
2. On rotation, `finishWriting` completes the file.
3. The file is **fsync'd**, renamed atomically to its final name, and the directory is fsync'd.
4. `manifest.json` is rewritten atomically and fsync'd.
5. All writers rotate at the same logical instant, so video and audio boundaries stay aligned across pause and resume.

Because the rename is atomic and the manifest is written after it, a crash can land in two places:

- **Before the rename** — the partial file is discarded; the previous finalized segment is intact.
- **Between the rename and the manifest write** — the file exists on disk but is missing from the manifest.

Recovery handles both. It unions the manifest's segment list with the files actually on disk, so the orphaned file is recovered rather than lost.

## What a crash costs

At most the current 30-second segment per source. Everything finalized before that is a valid, playable file.

The segment length is configurable in `RecorderSettings.segmentSeconds` (default 30). Shorter segments lose less on a crash but rotate more often.

## Recovery on next launch

When RecBar starts, it scans for unfinished sessions. If it finds one, an amber banner appears in the panel:

> **1 interrupted recording** — Rebuild playable files from the saved segments

Click **Recover**. RecBar then:

1. unions the manifest's segment list with the files on disk;
2. merges the video segments and every audio chain with AVFoundation passthrough (no re-encode);
3. writes `recording.mp4`, `camera.mp4`, and the standalone `audio/*.m4a` files;
4. marks the manifest `recovered` and records which in-progress segment was lost.

The recovered files keep the original track layout: system audio plus every microphone in the screen file, microphones only in the camera file.

## What recovery cannot do

- It cannot recover a segment that was never finalized. That is the 30-second window.
- It cannot repair a file that the filesystem itself corrupted.
- It cannot bring back a source that was never started. If system audio failed at the beginning, the recovered file has no system-audio track.

## Keeping the segments

Turn on **Keep segment files** before recording if you want the chunks kept after a successful merge. They are useful for:

- verifying the merge before deleting the originals;
- manual repair with `ffmpeg`;
- extracting a single source without touching the final file.

The cost is disk space: the segments and the merged files coexist.

## Testing recovery

The repository includes a headless recovery test:

```bash
.build/release/RecBar --selftest-recovery
```

It writes three segments per track, records only the first two in the manifest to simulate a crash between the rename and the manifest write, adds stale partial files, then scans and recovers the session. A passing run prints:

```
SELFTEST-RECOVERY scan: screen=3 camera=3 audioTracks=2
SELFTEST-RECOVERY merged screen: duration=3.00s tracks=v1/a2 bytes=102352
SELFTEST-RECOVERY merged camera: duration=3.00s tracks=v1/a1 bytes=44284
SELFTEST-RECOVERY PASS
```

## If a merge fails

The segments are kept and the manifest is marked `failed`. The session still appears in the recovery banner on the next launch. You can also open `segments/` directly; the chunks are valid files.

## Related pages

- [[Output Files]]
- [[Troubleshooting]]
- [[Architecture]]
