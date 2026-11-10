# Contributing

RecBar is MIT licensed and open to contributions.

## Before you start

- Search the [issues](https://github.com/pukrvi/RecBar/issues) to avoid duplicate work.
- For a large change, open an issue first so the approach can be discussed.
- Keep changes focused. A bug fix should not also restyle the panel.

## Development setup

```bash
git clone git@github.com:pukrvi/RecBar.git
cd RecBar
swift build -c release --product RecBar
./scripts/build_app.sh
```

Requirements: macOS 15+, Apple Silicon, Command Line Tools. Full Xcode is not required.

## Tests

Run both headless self-tests before opening a pull request:

```bash
.build/release/RecBar --selftest
.build/release/RecBar --selftest-recovery
```

They do not need screen, microphone, or camera permission. A pull request that changes capture, writing, merging, or recovery should keep both passing.

## Style

- Match the surrounding Swift style: small focused types, explicit names, comments only where the reason is not obvious.
- Do not add SwiftUI `@State`, `@Binding`, or other macros that require the `SwiftUIMacros` plugin. Use `PanelModel` and `@Published` instead.
- Keep the panel usable at 380 pt wide.
- Keep the status item compact when idle. It should expand only to show the timer.
- Use the existing white and black menu-bar SVG variants rather than template tinting.
- Do not add network code or telemetry.

## Pull requests

1. Fork the repository and create a branch.
2. Make the change and run the tests.
3. Describe what changed, why, and how you tested it.
4. Include a screenshot for UI changes.
5. Link the issue the change addresses.

## Reporting bugs

Include:

- macOS version and Mac model;
- RecBar version from the panel footer;
- steps to reproduce;
- expected and actual behavior;
- the relevant part of `manifest.json`, with private paths removed;
- a screenshot or screen recording if the bug is visual.

## License

By contributing, you agree that your contribution is licensed under the MIT License. See [LICENSE](https://github.com/pukrvi/RecBar/blob/main/LICENSE).
