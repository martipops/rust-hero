# Getting help

| You want to... | Go here |
|---|---|
| Ask a question or get help setting up | [Discussions > Q&A](https://github.com/martipops/rust-hero/discussions/categories/q-a) |
| Share an idea | [Discussions > Ideas](https://github.com/martipops/rust-hero/discussions/categories/ideas) |
| Report something broken | [Bug report](https://github.com/martipops/rust-hero/issues/new?template=bug_report.yml) |
| Get a guitar working | [Controller report](https://github.com/martipops/rust-hero/issues/new?template=controller_support.yml) |
| Report a security problem | [Security policy](SECURITY.md) |

Before you ask, check the [manual](https://rusthero.net/docs) and search the existing issues and discussions.

## Quick fixes

If the game runs badly, set **Settings > Video > Graphics** to **Performance**.

If notes and music feel out of sync, run **Guided Calibration** in **Settings > Calibration**.

If songs don't show up, add their folder under **Settings > Songs**. Each song needs a `notes.chart` or `notes.mid` with its audio, or a single `.sng` file.

If a Wii remote won't connect:
- On Linux, hold **1** and **2** on the remote while you're in a menu. Don't pair it in the system's Bluetooth settings first. If it still doesn't connect, turn on the Wii remote search under **Controllers** to keep searching for a minute.
- On macOS, open **Controllers**, turn on **Pair a Wii remote** and press the red **SYNC** button under the battery cover. Holding 1 and 2 doesn't work on a Mac. After that first pairing, any button connects it.
- On Windows, open **Controllers** and press the red **SYNC** button under the battery cover. Once is usually enough. From then on, press **A** to connect the remote. If it doesn't come back with **A**, press **SYNC** once more. Remotes you paired with an older version of the game can need that. If SYNC doesn't work, hold **1** and **2** until its lights flash, each time you turn the remote on. With several remotes, press **SYNC** on one after the other: four have worked at once that way. We haven't tested pressing it on two at the same moment. There's nothing to set up in Windows' Bluetooth settings.

If a USB guitar has its buttons mixed up, open it under **Controllers** and run **Guided Setup**.

If macOS says the game is damaged or can't be opened, follow the macOS steps under [Installing on macOS](https://rusthero.net/docs/getting-started#installing-on-macos).
