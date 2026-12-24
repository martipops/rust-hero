# Contributing to Rust Hero

Thanks for helping out. Rust Hero is closed source, so this repository has no code in it. The most useful things you can do are report bugs, tell us how your controller behaves, and share ideas.

## Reporting bugs

1. Search the [open issues](https://github.com/martipops/rust-hero/issues) first. If someone already reported it, add a 👍 and any new details there instead of opening a new issue.
2. Save a diagnostics file. In the game go to **Settings > Sound > Save diagnostics**. To add a sound test, close the game and run it with `--diagnose`: the bug report form has the command for your system. The file leaves out your name and folders, and song names are left out unless you turn on **Song names in diagnostics**.
3. [Open a bug report](https://github.com/martipops/rust-hero/issues/new?template=bug_report.yml) and attach the file.

Diagnostics files are saved in:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\Rust Hero\diagnostics\` |
| macOS | `~/Library/Application Support/Rust Hero/diagnostics/` |
| Linux | `~/.config/rust-hero/diagnostics/` |

A good bug report has:

- The Rust Hero version and your operating system.
- The controller you were using.
- Steps that make it happen, starting from the main menu.
- What you expected, and what happened instead.
- A screenshot or short video if it's something you can see.

One bug per issue, please. It keeps things easy to track and close.

## Controller reports

If your guitar isn't recognized, has buttons mixed up, or its whammy or tilt acts strangely, [open a controller report](https://github.com/martipops/rust-hero/issues/new?template=controller_support.yml). Tell us the exact model, how it's connected (USB, wireless dongle, Bluetooth or a Wii remote) and what you see on the device page under **Controllers**.

Reports that a guitar works fine are welcome too. Many of the built-in layouts haven't been tried on real hardware yet.

## Feature ideas

Start bigger ideas in [Discussions > Ideas](https://github.com/martipops/rust-hero/discussions) so others can weigh in. For a small, clear request, use the [feature request form](https://github.com/martipops/rust-hero/issues/new?template=feature_request.yml).

Check the [comparison table](https://rusthero.net/docs/faq#rust-hero-vs-clone-hero) and search first, since a lot is already planned. An open request doesn't mean it will be built, and nothing has a date.

## Discussions etiquette

- Use **Q&A** for questions and mark the answer that solved it.
- Keep each thread about one topic.
- Be kind and patient.
- Don't share or ask for copyrighted songs, charts, audio or game files. Link to where charts are officially published instead.
- Don't post personal information, yours or anyone else's. Check screenshots and logs before you post them.
- Follow the [code of conduct](CODE_OF_CONDUCT.md).

## Pull requests

Rust Hero is closed source, so code pull requests can't be accepted, and there's no code here to change. Small fixes to this repository's documents are welcome. For anything else, please open an issue or a discussion instead.

## Translations and charts

Translations and community chart or pack contributions may come later. How they'll work hasn't been decided yet. Watch [Discussions](https://github.com/martipops/rust-hero/discussions) for news.
