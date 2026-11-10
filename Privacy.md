# Privacy

RecBar is local-only.

- **No network code.** RecBar does not make HTTP requests, upload recordings, or contact a server.
- **No telemetry.** There are no analytics, crash reporters, or usage counters.
- **No account.** There is nothing to sign in to.
- **Recordings stay on your Mac.** They are written under `~/Movies/RecBar/`.
- **Settings stay on your Mac.** They are written to `~/Library/Application Support/RecBar/settings.json`.

## Permissions

RecBar asks for only the permissions it needs:

| Permission | Why |
|---|---|
| **Screen Recording** | Capture the display and system audio |
| **Microphone** | Record selected microphones |
| **Camera** | Record the optional webcam file |

You can deny Microphone or Camera and still record the screen. Denying Screen Recording prevents recording entirely.

macOS may show a system privacy indicator while the screen, microphone, or camera is in use. That indicator is controlled by macOS, not RecBar.

## What is in a session folder

- the screen recording;
- the optional camera recording;
- standalone audio backups;
- a manifest with settings, source names, and segment metadata.

The manifest can contain device names (for example, a microphone's name) and file paths. Treat a session folder as you would any other screen recording: it may contain private information.

## Deleting your data

- Delete a session: remove its folder under `~/Movies/RecBar/`.
- Reset settings: delete `~/Library/Application Support/RecBar/settings.json`.
- Remove everything: uninstall the app, then delete both folders above.

## Related pages

- [[Output Files]]
- [[FAQ]]
