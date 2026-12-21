<p align="center">
  <img src=".github/assets/banner.png" alt="Rust Hero" width="720">
</p>

<p align="center">
  <b>A rhythm game for your plastic guitar that plays your Clone Hero songs.</b>
</p>

<p align="center">
  <a href="https://github.com/martipops/rust-hero/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/martipops/rust-hero?include_prereleases&label=release&color=b5532a"></a>
  <a href="https://github.com/martipops/rust-hero/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/martipops/rust-hero/total?color=6b6f73"></a>
  <a href="https://github.com/martipops/rust-hero/discussions"><img alt="Discussions" src="https://img.shields.io/github/discussions/martipops/rust-hero?color=6b6f73"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-6b6f73">
</p>

<p align="center">
  <a href="https://github.com/martipops/rust-hero/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#controllers">Controllers</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="https://github.com/martipops/rust-hero/discussions">Discussions</a> ·
  <a href="#reporting-bugs">Report a bug</a>
</p>

---

Rust Hero is a five-fret guitar rhythm game written from scratch in Rust. Point it at the songs you already have for Clone Hero and play them on a Wii guitar, a USB or Bluetooth guitar, or the keyboard, alone, with friends on the couch, or online peer to peer with no game server to host. The look is worn steel, fire and tube amps.

> [!NOTE]
> Rust Hero is in early development. This repository is where releases, bug reports and discussions live. The game is closed source, so there's no code here.

## Screenshots

Screenshots are coming with the first release.

<!--
<p align="center">
  <img src=".github/assets/screenshots/main-menu.png" alt="Main menu" width="49%">
  <img src=".github/assets/screenshots/gameplay.png" alt="Gameplay" width="49%">
</p>
<p align="center">
  <img src=".github/assets/screenshots/songs.png" alt="Song list" width="49%">
  <img src=".github/assets/screenshots/online.png" alt="Online lobby" width="49%">
</p>
-->

## Features

**Your songs**
- Plays Clone Hero songs (`notes.chart`, `notes.mid` and `.sng`) on guitar, rhythm, bass and keys, from Easy to Expert.
- Finds your Clone Hero song folders on its own, and only ever reads them.
- A built-in song browser: search the Chorus Encore chart library and download charts straight into your library, ready to play without a restart.
- Fast song list for big libraries: search, sort, filters, jump by letter or year, favorites, and setlists that play song after song.

**Playing**
- Star power, HOPOs, tap notes, sustains with whammy, solos and lyrics.
- Practice mode: loop any range of sections at a slower or faster speed.
- Song speed from 50% to 200%, rewind a moment when you unpause, and a countdown after long breaks.
- Modifiers such as all strums, mirror, strumless HOPOs, precision mode, Brutal and Lights Out.
- A guided audio and video calibration wizard, plus calibration from the pause menu without restarting the song.
- No Fail by default.

**Together**
- Local multiplayer: up to four players on one screen, each with their own highway and profile. Join or drop out from the menus.
- Peer-to-peer online play with no game server to host: players connect directly when they can, and through a relay when they can't. Invite friends, find games on your LAN, or share a join ticket. Password lobbies, spectating and synced band results.
- Songs one player is missing can be sent over by the others in the lobby.
- An optional **Force relay only** mode for streamers: every connection goes through a relay, so other players don't see your IP address.

**Make it yours**
- Profiles with their own scores, note speed, highway length, lefty flip and tilt settings.
- Packs can replace the notes, highway, sounds and effects, and Clone Hero `colors.ini` files load too.
- Graphics from Performance to Full, so it runs on modest hardware.

## Install

Grab the file for your system from the [latest release](https://github.com/martipops/rust-hero/releases/latest). Songs aren't included: bring your own, or download some with the in-game song browser.

<details open>
<summary><b>Windows</b> (64-bit)</summary>

1. Download `rust-hero-<version>-windows-x86_64.zip`.
2. Right-click it and choose **Extract All**.
3. Open the folder and run `rust-hero.exe`.
4. The game isn't signed yet, so Windows SmartScreen may warn you. Click **More info**, then **Run anyway**.

</details>

<details>
<summary><b>macOS</b> (Apple Silicon and Intel)</summary>

1. Download `rust-hero-<version>-macos-universal.tar.gz` and double-click it to unpack.
2. The game isn't notarized yet, so macOS blocks it the first time. Open Terminal in the unpacked folder and run:
   ```sh
   xattr -dr com.apple.quarantine .
   ```
3. Open **Rust Hero** from that folder.

</details>

<details>
<summary><b>Linux</b> (x86_64)</summary>

1. Download `rust-hero-<version>-linux-x86_64.tar.gz`.
2. Unpack and run it:
   ```sh
   tar xf rust-hero-*-linux-x86_64.tar.gz
   cd rust-hero-*-linux-x86_64
   ./rust-hero
   ```
3. You need glibc 2.35 or newer (Ubuntu 22.04, Debian 12, SteamOS 3 or later) and the PipeWire, D-Bus, ALSA and Fontconfig libraries, which most desktop distros already have. Wii remotes use BlueZ.
4. If the folder has a `share` folder, copy it into `~/.local/share/` to add Rust Hero to your app menu:
   ```sh
   cp -r share/. ~/.local/share/
   ```

</details>

Each release has a `SHA256SUMS` file if you want to check your download.

## System requirements

| | Minimum |
|---|---|
| **Windows** | Windows 10 or 11, 64-bit, a CPU with SSE4.1 |
| **macOS** | macOS 11 Big Sur or newer, Apple Silicon or Intel |
| **Linux** | A 64-bit desktop distro with glibc 2.35 or newer (Ubuntu 22.04, Debian 12, SteamOS 3 or later), PipeWire, and X11 or Wayland |
| **Graphics** | A GPU with Vulkan, Metal or DirectX 12 |
| **Input** | A guitar controller, or the keyboard |

## Controllers

| Controller | Status |
|---|---|
| **Wii guitars** (through a Wii remote) | Supported. On Linux, hold **1** and **2** on the remote while in a menu and it connects. On macOS and Windows, pair the remote first, then press **A**. |
| **Xbox 360 guitars**, wired or with the wireless receiver | Known layouts built in |
| **PS3 Guitar Hero dongles** | Known layouts built in |
| **Rock Band Stratocasters** (Xbox 360, PS3, Wii) | Known layouts built in |
| **PDP Riffmaster**, **CRKD Gibson Les Paul**, **Santroller**, **Raphnet Wii-to-USB** | Known layouts built in |
| **Any other USB or Bluetooth guitar or gamepad** | Map it in about 15 seconds with **Guided Setup** on its page under **Controllers** |
| **Keyboard and mouse** | Supported, with rebindable keys |

Not every guitar on this list has been tried on real hardware yet. If yours misbehaves, or isn't listed, please [open a controller report](https://github.com/martipops/rust-hero/issues/new?template=controller_support.yml).

Drums and vocals aren't playable yet.

## FAQ

<details>
<summary><b>Is this Clone Hero?</b></summary>

No. Rust Hero is a separate game built from scratch. It reads the same song formats so you can use the library you already have, and it isn't affiliated with Clone Hero or its developers.

</details>

<details>
<summary><b>Where do I get songs?</b></summary>

Use **Browse songs** in the main menu to search and download charts, or point the game at any folder of Clone Hero songs under **Settings > Songs**. If you have Clone Hero installed, its song folders are picked up automatically.

</details>

<details>
<summary><b>Will it touch my Clone Hero folders or scores?</b></summary>

No. Rust Hero only reads Clone Hero's song folders. Its own settings, profiles, scores and song cache live in its own folder.

</details>

<details>
<summary><b>Do I need to host a server or make an account to play online?</b></summary>

No. Online play is peer to peer: there's no game server to host and no account to make. Players connect to each other directly when they can. When a direct connection isn't possible, the connection goes through a relay instead. Turn on **Force relay only** to always use a relay, so other players never see your IP address.

</details>

<details>
<summary><b>Why is there no source code here?</b></summary>

Rust Hero is closed source for now. This repository exists for releases, bug reports, controller reports and discussions.

</details>

<details>
<summary><b>My notes and music feel out of sync.</b></summary>

Run **Guided Calibration** in **Settings > Calibration**. TVs and wireless headphones add delay, and calibration takes it out.

</details>

## Reporting bugs

1. Check the [open issues](https://github.com/martipops/rust-hero/issues) to see if it's already reported.
2. Save a diagnostics file: **Settings > Sound > Save diagnostics**, or close the game and run `rust-hero --diagnose` to include a sound test too. The file leaves out your name and folders.
3. [Open a bug report](https://github.com/martipops/rust-hero/issues/new?template=bug_report.yml) and attach the file.

Diagnostics files are saved in:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\Rust Hero\diagnostics\` |
| macOS | `~/Library/Application Support/Rust Hero/diagnostics/` |
| Linux | `~/.config/rust-hero/diagnostics/` |

Found a security problem? Please don't open an issue. See [SECURITY.md](SECURITY.md).

## Links

- [Releases](https://github.com/martipops/rust-hero/releases)
- [Discussions](https://github.com/martipops/rust-hero/discussions): questions, ideas and show and tell
- [Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md)

<p align="center"><sub>Rust Hero is not affiliated with Clone Hero, Guitar Hero, Rock Band, Activision, Harmonix or Nintendo. Trademarks belong to their owners.</sub></p>
