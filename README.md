<p align="center">
  <img src=".github/assets/banner.png" alt="Rust Hero" width="760">
</p>

<p align="center">
  <b>A rhythm game for your plastic guitar that plays your Clone Hero songs.</b>
</p>

<p align="center">
  <a href="#download"><img alt="First pre-release coming soon" src="https://img.shields.io/badge/pre--release-coming%20soon-b5532a"></a>
  <img alt="Windows, macOS and Linux" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-6b6f73">
  <a href="https://github.com/martipops/rust-hero/discussions"><img alt="Discussions" src="https://img.shields.io/github/discussions/martipops/rust-hero?color=6b6f73"></a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="#how-rust-hero-compares-to-clone-hero">Compared to Clone Hero</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#controllers">Controllers</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#reporting-bugs">Report a bug</a>
</p>

Rust Hero is a five-fret guitar game built from scratch in Rust. Point it at the songs you already have for Clone Hero and play them on a Wii guitar, a USB or Bluetooth guitar, or your keyboard. Play alone, with up to four people on one screen, or online with friends. Everything is worn steel, fire and tube amps.

The game is closed source. This repository holds the releases, bug reports and discussions, with no code.

## Download

> [!IMPORTANT]
> There's no public release yet, so there's nothing to download today. The first pre-release is coming soon. To hear when it's out, click **Watch** at the top of this page, choose **Custom**, tick **Releases** and click **Apply**.

<table>
  <tr>
    <th width="33%">Windows</th>
    <th width="33%">macOS</th>
    <th width="33%">Linux</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/martipops/rust-hero/releases"><img alt="Windows: coming soon" src="https://img.shields.io/badge/Windows-coming%20soon-555a5e?style=for-the-badge"></a><br>
      <sub>Windows 10 or 11, 64-bit</sub>
    </td>
    <td align="center">
      <a href="https://github.com/martipops/rust-hero/releases"><img alt="macOS: coming soon" src="https://img.shields.io/badge/macOS-coming%20soon-555a5e?style=for-the-badge"></a><br>
      <sub>macOS 11 or newer, Apple Silicon and Intel</sub>
    </td>
    <td align="center">
      <a href="https://github.com/martipops/rust-hero/releases"><img alt="Linux: coming soon" src="https://img.shields.io/badge/Linux-coming%20soon-555a5e?style=for-the-badge"></a><br>
      <sub>64-bit, glibc 2.35 or newer</sub>
    </td>
  </tr>
</table>

When a release is out, it will be on the [Releases page](https://github.com/martipops/rust-hero/releases) with one file for each system and a `SHA256SUMS` file to check your download. Songs won't be included: bring your own, or download charts from inside the game.

The steps below are for when the first release is out.

<details>
<summary><b>Installing on Windows</b></summary>

1. Download `rust-hero-<version>-windows-x86_64.zip`.
2. Right-click it and choose **Extract All**.
3. Open the folder and run `rust-hero.exe`.
4. The game isn't signed yet, so Windows SmartScreen may warn you. Click **More info**, then **Run anyway**.

</details>

<details>
<summary><b>Installing on macOS</b></summary>

1. Download `rust-hero-<version>-macos-universal.tar.gz` and double-click it to unpack.
2. The game isn't notarized yet, so macOS blocks it the first time. Open Terminal in the unpacked folder and run:
   ```sh
   xattr -dr com.apple.quarantine .
   ```
3. Open **Rust Hero** from that folder.

</details>

<details>
<summary><b>Installing on Linux</b></summary>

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

## Screenshots

<p align="center">
  <img src=".github/assets/screenshots/01-star-power.png" alt="A song in star power, with lightning across the frets" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src=".github/assets/screenshots/02-streak-flames.png" alt="Fire on the frets during a long streak"></td>
    <td width="50%"><img src=".github/assets/screenshots/03-four-players.png" alt="Four players on one screen"></td>
  </tr>
  <tr>
    <td align="center"><sub>Fire on every hit</sub></td>
    <td align="center"><sub>Four players on one screen</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/screenshots/04-main-menu.png" alt="The main menu"></td>
    <td width="50%"><img src=".github/assets/screenshots/05-songs.png" alt="The song list with a song's details"></td>
  </tr>
  <tr>
    <td align="center"><sub>Main menu</sub></td>
    <td align="center"><sub>Your song list</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/screenshots/07-browse-songs.png" alt="Browsing and downloading charts"></td>
    <td width="50%"><img src=".github/assets/screenshots/06-results.png" alt="The results screen after a full combo"></td>
  </tr>
  <tr>
    <td align="center"><sub>Search and download charts in the game</sub></td>
    <td align="center"><sub>Results</sub></td>
  </tr>
</table>

<details>
<summary>Online play</summary>

<table>
  <tr>
    <td width="50%"><img src=".github/assets/screenshots/08-online-lobby.png" alt="An online lobby with room options"></td>
    <td width="50%"><img src=".github/assets/screenshots/09-friends.png" alt="The friends list with an invite"></td>
  </tr>
  <tr>
    <td align="center"><sub>Online lobby</sub></td>
    <td align="center"><sub>Friends and invites</sub></td>
  </tr>
</table>

</details>

<sub>All songs, names and scores in these screenshots are made-up demo data.</sub>

## Features

### Your songs
- Plays Clone Hero charts for guitar, bass, rhythm and keys, from Easy to Expert.
- Finds your Clone Hero song folders by itself and never changes anything in them.
- Search and download charts from Chorus Encore without leaving the game. New songs show up right away.
- Big libraries stay quick to browse, with search, sorting, filters, favorites and setlists.

### Playing
- Star power, HOPOs, taps, sustains with whammy, solos and lyrics.
- Practice mode loops any run of sections at the speed you pick. Away from 100% you hear a click track instead of the music for now.
- Play songs anywhere from half speed to double speed.
- Unpausing rewinds a moment so you can get back in, and long breaks get a countdown.
- Modifiers if you want a challenge: all strums, mirror, strumless HOPOs, precision timing, Brutal and Lights Out.
- A guided calibration gets your audio and video in sync, and you can fine-tune it from the pause menu mid-song.
- You can't fail out of a song unless you turn that on.

### Playing together
- Up to four players on one screen, each with their own highway and profile. Join or drop out from almost any menu.
- Online play is peer to peer, so nobody has to run a server. Invite friends, find games on your network, or share a join ticket.
- If a song in the lobby is missing for you, another player can send it over.
- Password lobbies, spectating and shared band results.
- Streamers can force every connection through a relay so other players never see their IP address.

### Making it yours
- Profiles keep their own scores, note speed, highway length, lefty flip and tilt settings.
- Packs can swap out the notes, highway, sounds and effects, and Clone Hero `colors.ini` files work too.
- Graphics go from Performance to Full, so you can trade looks for speed.

## How Rust Hero compares to Clone Hero

Rust Hero reads the same songs as Clone Hero, but the two games don't do all the same things yet. Planned items are on the [roadmap](#roadmap) and have no dates.

<sub>Compared with Clone Hero v1.1, last checked December 2026. If something here is wrong or out of date, please [open an issue](https://github.com/martipops/rust-hero/issues).</sub>

| | Rust Hero | Clone Hero |
|---|---|---|
| Five-fret guitar, bass, rhythm and keys | ✅ | ✅ |
| `.chart`, `.mid` and `.sng` songs | ✅ | ✅ |
| Local multiplayer on one screen | ✅ | ✅ |
| Online play | ✅ Peer to peer: invite friends, join on your network, or share a ticket. No server to set up | ✅ Create or join a server by address, or pick one from the server list |
| Songs in an online lobby | ✅ Browse everyone's songs together, and players can send each other songs they're missing | ✅ Plays songs that everyone in the lobby already has |
| Practice mode | ✅ At speeds other than 100% you hear a click track instead of the music for now | ✅ The music keeps playing at any speed |
| Song speed, modifiers and setlists | ✅ | ✅ |
| Songs included with the game | Planned | ✅ |
| Drums | Planned | ✅ |
| Six-fret guitar | Planned | ✅ |
| Versus mode | Planned | ✅ |
| Global leaderboards | Planned | ✅ |
| Public server list and dedicated servers | Planned | ✅ |
| Video backgrounds | Planned | ✅ |
| Sync offset for a single song | Planned | ✅ |
| Interface languages | English only for now | ✅ Many languages |

## Roadmap

What's being worked on, roughly in order. Plans can change, and there are no dates.

### Now: getting the first pre-release ready
- Testing on real hardware: USB and Bluetooth guitars, and online play between two computers.
- A few free songs that come with the game and play offline.
- A clear first-launch path for getting songs: browse and download, add a folder, or play the included songs.
- Warnings for songs with missing audio, before you start them.
- If the game ever crashes, it offers to save a report you can attach to a bug.
- Confirmation before quitting the game or ending a practice session.
- Buttons in Settings to open your songs and log folders, and a way to open a song's folder from the song list.
- A reset-to-default option on every settings page.

### Next: soon after release
- Practice with the music at any speed, with a choice to keep the pitch.
- Exact loop points in practice, and changing speed without pausing.
- An easier timing window for learning, and a way to see the timing window on the highway in practice.
- A history of your runs, with section accuracy, plus saved band scores.
- Skipping a song in a setlist from the pause menu, and a warning when a setlist song lacks your part.
- Dead zone and sensitivity settings for controllers.
- A sync offset for a single song, separate from your calibration.
- Picking your audio device, monitor and render resolution in Settings.
- A gamepad mode that plays notes on button press.
- FLAC audio support.

### Later
- Drums, including pro drums and five-lane charts.
- Six-fret guitar and bass.
- Versus mode, locally and online.
- Global leaderboards and a public server list.
- Importing a playlist from a link or a list of songs.
- Video backgrounds.
- More interface languages.
- Highway and color choices for each player.
- Tools for streamers, such as a now-playing text file for OBS.
- An AppImage or Flatpak for Linux, and a check for updates.

Have an idea that isn't here? Post it in [Discussions](https://github.com/martipops/rust-hero/discussions/categories/ideas).

## System requirements

| | Minimum |
|---|---|
| Windows | Windows 10 or 11, 64-bit, a CPU with SSE4.1 |
| macOS | macOS 11 Big Sur or newer, Apple Silicon or Intel |
| Linux | A 64-bit desktop distro with glibc 2.35 or newer (Ubuntu 22.04, Debian 12, SteamOS 3 or later), PipeWire, and X11 or Wayland |
| Graphics | A GPU with Vulkan, Metal or DirectX 12 |
| Input | A guitar controller, or the keyboard |

## Controllers

| Controller | Status |
|---|---|
| Wii guitars, through a Wii remote | Supported. On Linux, hold **1** and **2** on the remote while you're in a menu. On macOS, pair it once from **Controllers** with the red **SYNC** button under the battery cover, then any button connects it. On Windows, pair the remote with your computer first, then press **A**. |
| Xbox 360 guitars, wired or with the wireless receiver | Built in |
| PS3 Guitar Hero dongles | Built in |
| Rock Band Stratocasters (Xbox 360, PS3, Wii) | Built in |
| PDP Riffmaster, CRKD Gibson Les Paul, Santroller, Raphnet Wii-to-USB | Built in |
| Any other USB or Bluetooth guitar or gamepad | Map it in about 15 seconds with **Guided Setup** on its page under **Controllers** |
| Keyboard and mouse | Supported, and you can change the keys |

Not every guitar here has been tried on real hardware yet. If yours misbehaves or isn't listed, please [send a controller report](https://github.com/martipops/rust-hero/issues/new?template=controller_support.yml). Reports that a guitar works fine help too.

## FAQ

<details>
<summary><b>Is this Clone Hero?</b></summary>

No. Rust Hero is a separate game built from scratch. It reads the same song formats so you can use the library you already have, and it isn't affiliated with Clone Hero or its developers.

</details>

<details>
<summary><b>Where do I get songs?</b></summary>

Use **Browse songs** in the main menu to search and download charts, or add any folder of Clone Hero songs under **Settings > Songs**. If you have Clone Hero installed, Rust Hero picks up its song folders by itself.

</details>

<details>
<summary><b>Will it touch my Clone Hero folders or scores?</b></summary>

No. Rust Hero only reads Clone Hero's song folders. Its own settings, profiles, scores and song list live in a separate folder.

</details>

<details>
<summary><b>Do I need to host a server or make an account to play online?</b></summary>

No. Online play is peer to peer: there's no game server to host and no account to make. Players connect to each other directly when they can. When a direct connection isn't possible, the connection goes through a relay instead. Turn on **Force relay only** to always use a relay, so other players never see your IP address.

</details>

<details>
<summary><b>Why is there no source code here?</b></summary>

Rust Hero is closed source for now. This repository is for releases, bug reports, controller reports and discussions.

</details>

<details>
<summary><b>My notes and music feel out of sync.</b></summary>

Run **Guided Calibration** in **Settings > Calibration**. TVs and wireless headphones add delay, and calibrating takes it back out.

</details>

## Reporting bugs

1. Check the [open issues](https://github.com/martipops/rust-hero/issues) to see if someone already reported it.
2. Save a diagnostics file from **Settings > Sound > Save diagnostics**. The file leaves out your name and folders.
3. [Open a bug report](https://github.com/martipops/rust-hero/issues/new?template=bug_report.yml) and attach the file.

To include a sound test in the file, close the game, open a terminal in the folder you unpacked the game into, and run the line for your system:

| System | Command |
|---|---|
| Windows (PowerShell) | `.\rust-hero.exe --diagnose` |
| macOS | `"./Rust Hero.app/Contents/MacOS/rust-hero" --diagnose` |
| Linux | `./rust-hero --diagnose` |

Diagnostics files are saved in:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\Rust Hero\diagnostics\` |
| macOS | `~/Library/Application Support/Rust Hero/diagnostics/` |
| Linux | `~/.config/rust-hero/diagnostics/` |

Found a security problem? Please don't open an issue. See [SECURITY.md](SECURITY.md).

## Links

- [Releases](https://github.com/martipops/rust-hero/releases)
- [Discussions](https://github.com/martipops/rust-hero/discussions) for questions, ideas and showing off your runs
- [Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md)

<p align="center"><sub>Rust Hero is not affiliated with Clone Hero, Guitar Hero, Rock Band, Activision, Harmonix or Nintendo. Trademarks belong to their owners.</sub></p>
