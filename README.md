<p align="center">
  <img src=".github/assets/banner.png" alt="Rust Hero" width="760">
</p>

<p align="center">
  <b>A guitar game built from scratch that plays your Clone Hero library, and does a bunch of things Clone Hero doesn't.</b>
</p>

<p align="center">
  <a href="#download"><img alt="First pre-release coming soon" src="https://img.shields.io/badge/pre--release-coming%20soon-b5532a"></a>
  <img alt="Windows, macOS and Linux" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-6b6f73">
  <a href="https://github.com/martipops/rust-hero/discussions"><img alt="Discussions" src="https://img.shields.io/github/discussions/martipops/rust-hero?color=6b6f73"></a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#rust-hero-vs-clone-hero">vs Clone Hero</a> ·
  <a href="#whats-different">What's different</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#reporting-bugs">Report a bug</a>
</p>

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

<sub>The songs in these screenshots are public-domain classical pieces, and the player names, IDs and scores are made-up demo data.</sub>


## Rust Hero vs Clone Hero

Same songs, different game. This is what each one has today, and what's still coming to Rust Hero.

✅ has it · 🟡 planned or partly there · ❌ doesn't have it

| | Rust Hero | Clone Hero |
|---|:---:|:---:|
| **Only in Rust Hero** | | |
| Search and download charts without leaving the game | ✅ | ❌ |
| Pair a Wii guitar from inside the game, Mac included | ✅ | ❌ |
| Friends list with online status and invites | ✅ | ❌ |
| Players in a lobby send each other the songs they're missing | ✅ | ❌ |
| Vote on the next song in a lobby, or have the pick rotate automatically | ✅ | ❌ |
| Online lobby size | ✅ up to 32 peers | ✅ 4 players, plus spectators |
| **Both** | | |
| Five-fret guitar, bass, rhythm and keys | ✅ | ✅ |
| `.chart`, `.mid` and `.sng` songs | ✅ | ✅ |
| Local multiplayer on one screen | ✅ | ✅ |
| Password lobbies and spectating | ✅ | ✅ |
| Song speed, modifiers and setlists | ✅ | ✅ |
| Calibration tool | ✅ | ✅ |
| **Still coming to Rust Hero** | | |
| Practice with the music at any speed | 🟡 music at 100%, click track at other speeds | ✅ |
| Drums | 🟡 | ✅ |
| Six-fret guitar | 🟡 | ✅ |
| Versus mode | 🟡 | ✅ |
| Global leaderboards | 🟡 | ✅ |
| Public server list | 🟡 | ✅ |
| Songs included with the game | 🟡 | ✅ |
| Video backgrounds | 🟡 | ✅ |
| Sync offset for a single song | 🟡 | ✅ |
| Interface languages | 🟡 English only for now | ✅ |

<sub>Compared with Clone Hero v1.1, checked December 2026. Something wrong or out of date? <a href="https://github.com/martipops/rust-hero/issues">Open an issue</a> and it gets fixed.</sub>

## What's different

- **Nothing floats over the notes.** Score, multiplier and streak are 3D props bolted to the highway, so the screen is just the board and the stage.
- **Every hit throws a full flame,** even on fast runs. Fire on the frets, lightning in star power.
- **Pair your Wii guitar from inside the game.** Hold 1 and 2 on Linux, or pair once with the SYNC button on a Mac. Star power makes it rumble.
- **Online with no server and no port forwarding.** Add friends, invite them, and play. If a direct connection fails it goes through a relay. Streamers can turn on **Force relay only** before joining a lobby so other players don't see their IP.
- **Results tell you if you're rushing or dragging,** with your average timing and an early/late split.
- **Calibrate mid-song.** Pause, change your delays, and see the highway move right there.
- **Unpausing rewinds a second and a half** so you're not dropped back in cold.
- **Tune how hits feel.** Three feedback styles, each with its own impact, wave and motion levels.
- **Three copies of the same chart show up once,** with a badge saying how many you have.
- **Packs can swap the notes, highway, sounds and effects,** and Clone Hero `colors.ini` files load too.

## FAQ

<details>
<summary><b>Is this Clone Hero?</b></summary>

No. Rust Hero is its own game, written from scratch. It reads the same song formats so your library works, and it isn't affiliated with Clone Hero or its developers.

</details>

<details>
<summary><b>Can I use my Clone Hero songs?</b></summary>

Yes. If Clone Hero is installed, Rust Hero finds its song folders by itself. You can add any other folder under **Settings > Songs**. It plays song folders with a `notes.chart` or `notes.mid`, and `.sng` files. Audio can be OGG, MP3, WAV or Opus. FLAC isn't supported yet.

Need songs? **Browse songs** on the main menu searches the Chorus Encore library and downloads charts straight into your list.

</details>

<details>
<summary><b>Will it mess with my Clone Hero folders or scores?</b></summary>

No. Rust Hero only reads Clone Hero's song folders. Its settings, profiles, scores and song list live in their own folder.

</details>

<details>
<summary><b>Do my controllers work?</b></summary>

| Controller | Status |
|---|---|
| Wii guitars, through a Wii remote | Supported, see the next question |
| Xbox 360 guitars, wired or with the wireless receiver | Built in |
| PS3 Guitar Hero dongles | Built in |
| Rock Band Stratocasters (Xbox 360, PS3, Wii) | Built in |
| PDP Riffmaster, CRKD guitars, Santroller, Raphnet Wii-to-USB | Built in |
| Any other USB or Bluetooth guitar or gamepad | Map it in about 15 seconds with **Guided Setup** on its page under **Controllers** |
| Keyboard and mouse | Supported, and you can change the keys |

Not every guitar on this list has been tried on real hardware yet. If yours acts up or isn't listed, [send a controller report](https://github.com/martipops/rust-hero/issues/new?template=controller_support.yml). Telling us it works fine helps too.

</details>

<details>
<summary><b>How do I connect a Wii guitar?</b></summary>

- **Linux:** in any menu, hold **1** and **2** on the remote until the lights flash. Don't pair it in your Bluetooth settings first.
- **macOS:** open **Controllers**, turn on **Pair a Wii remote**, then press the red **SYNC** button under the battery cover. Allow Bluetooth if macOS asks. You only do this once. After that, any button on the remote connects it. Holding 1 and 2 doesn't work on a Mac.
- **Windows:** pair the remote with Windows first, then press **A** on it. This hasn't been tried with a real remote yet.

</details>

<details>
<summary><b>Do I need a server or an account to play online?</b></summary>

No. Online play is peer to peer: no server to host, no account to make. Players connect to each other directly when they can, and through a relay when they can't. To keep your IP address hidden from other players, turn on **Force relay only** before you join a lobby. It takes effect from the next lobby you join, not the one you're already in. You can add friends, invite them, find games on your network, or share a join ticket.

</details>

<details>
<summary><b>Is it free?</b></summary>

Yes. It's free to download, forever. It will never be a paid game.

</details>

<details>
<summary><b>Is it open source?</b></summary>

Not yet. Rust Hero is closed source for its first releases, so there's no code here, just releases, bug reports and discussions. Whether and when that changes hasn't been decided.

</details>

<details>
<summary><b>What do I need to run it?</b></summary>

| | Minimum |
|---|---|
| Windows | Windows 10 or 11, 64-bit, a CPU with SSE4.1 |
| macOS | macOS 11 Big Sur or newer, Apple Silicon or Intel |
| Linux | 64-bit, glibc 2.35 or newer (Ubuntu 22.04, Debian 12, SteamOS 3 or later), PipeWire, X11 or Wayland |
| Graphics | A GPU with Vulkan, Metal or DirectX 12 |
| Input | A guitar controller, or the keyboard |

On an older or integrated GPU, set **Graphics** to **Performance**. It hasn't been tested on a wide range of machines yet, so if it runs badly on yours, a [bug report](https://github.com/martipops/rust-hero/issues/new?template=bug_report.yml) with your diagnostics file helps.

</details>

<details>
<summary><b>My notes and music feel out of sync.</b></summary>

Run **Guided Calibration** in **Settings > Calibration**. TVs and wireless headphones add delay, and calibrating takes it back out. You can also fine-tune it from the pause menu mid-song.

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

<p align="center"><sub>Rust Hero is not affiliated with Clone Hero, Guitar Hero, Rock Band, Activision, Harmonix or Nintendo. Trademarks belong to their owners.</sub></p>
