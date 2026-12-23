<p align="center">
  <img src=".github/assets/banner.png" alt="Rust Hero" width="760">
</p>

<p align="center">
  <b>Play your Clone Hero songs, invite friends without hosting a server and download charts in the game.</b>
</p>

<p align="center">
  <a href="https://github.com/martipops/rust-hero/releases"><img alt="v0.1.0-pre.2" src="https://img.shields.io/badge/pre--release-v0.1.0--pre.2-b5532a"></a>
</p>

<table>
  <tr>
    <th width="33%">Windows</th>
    <th width="33%">macOS</th>
    <th width="33%">Linux</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/martipops/rust-hero/releases/download/v0.1.0-pre.2/rust-hero-0.1.0-pre.2-windows-x86_64.msi"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-b5532a?style=for-the-badge"></a><br>
      <sub>Windows 10 or 11, 64-bit</sub>
    </td>
    <td align="center">
      <a href="https://github.com/martipops/rust-hero/releases/download/v0.1.0-pre.2/rust-hero-0.1.0-pre.2-macos-universal.dmg"><img alt="Download for macOS" src="https://img.shields.io/badge/Download-macOS-b5532a?style=for-the-badge"></a><br>
      <sub>macOS 11 or newer, Apple Silicon and Intel</sub>
    </td>
    <td align="center">
      <a href="https://github.com/martipops/rust-hero/releases/download/v0.1.0-pre.2/rust-hero-0.1.0-pre.2-linux-x86_64.AppImage"><img alt="Download for Linux" src="https://img.shields.io/badge/Download-Linux-b5532a?style=for-the-badge"></a><br>
      <sub>64-bit, glibc 2.35 or newer</sub>
    </td>
  </tr>
</table>

This early test build supports five-fret parts only. Windows has had the least testing. [Bug reports](#reporting-bugs) are welcome.

[Install instructions](#installation) · [Compare with Clone Hero](#rust-hero-vs-clone-hero) · [FAQ](#faq) · [Discussions](https://github.com/martipops/rust-hero/discussions)

## Screenshots

<p align="center">
  <img src=".github/assets/screenshots/02-streak-flames.png" alt="Fire on the frets during a long streak" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src=".github/assets/screenshots/01-star-power.png" alt="A song in star power, with lightning across the frets"></td>
    <td width="50%"><img src=".github/assets/screenshots/03-four-players.png" alt="Four players on one screen"></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/screenshots/04-main-menu.png" alt="The main menu"></td>
    <td width="50%"><img src=".github/assets/screenshots/05-songs.png" alt="The song list with a song's details"></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/screenshots/07-browse-songs.png" alt="Browsing and downloading charts"></td>
    <td width="50%"><img src=".github/assets/screenshots/06-results.png" alt="The results screen after a full combo"></td>
  </tr>
</table>

<details>
<summary>Online play</summary>

<table>
  <tr>
    <td width="50%"><img src=".github/assets/screenshots/08-online-lobby.png" alt="An online lobby with room options"></td>
    <td width="50%"><img src=".github/assets/screenshots/09-friends.png" alt="The friends list with an invite"></td>
  </tr>
</table>

</details>

<sub>The songs in these screenshots are public-domain classical pieces, and the player names, IDs and scores are made-up demo data.</sub>

## Main features

- **Play with friends.** See who’s online, invite them and vote on the next song.
- **Missing a song? Your friend sends it.** Players in a lobby get the songs they don't have from each other.
- **Get charts in the game.** Search Chorus Encore and download straight into your song list.
- **Pair a Wii guitar** from the game on Linux and macOS.

## Installation

Check your download against [SHA256SUMS](https://github.com/martipops/rust-hero/releases/download/v0.1.0-pre.2/SHA256SUMS). Bring your own songs or download charts in the game.

<details>
<summary><b>Installing on Windows</b></summary>

1. Download `rust-hero-0.1.0-pre.2-windows-x86_64.msi` and open it. It installs for your account only and needs no admin rights.
2. The game isn't signed yet, so Windows SmartScreen may warn you. Click **More info**, then **Run anyway**.
3. Open **Rust Hero** from the Start menu.

Rather not install it? Download [the ZIP](https://github.com/martipops/rust-hero/releases/download/v0.1.0-pre.2/rust-hero-0.1.0-pre.2-windows-x86_64.zip), extract it and run `rust-hero.exe`.

</details>

<details>
<summary><b>Installing on macOS</b></summary>

1. Download `rust-hero-0.1.0-pre.2-macos-universal.dmg`, open it and drag **Rust Hero** to **Applications**.
2. Open it from Applications. The game isn't notarized yet, so macOS blocks it the first time.
3. Go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway** beside Rust Hero.

You can also remove the block in Terminal:
```sh
xattr -dr com.apple.quarantine "/Applications/Rust Hero.app"
```

</details>

<details>
<summary><b>Installing on Linux</b></summary>

1. Download `rust-hero-0.1.0-pre.2-linux-x86_64.AppImage`.
2. Make it executable and run it:
   ```sh
   chmod +x rust-hero-0.1.0-pre.2-linux-x86_64.AppImage
   ./rust-hero-0.1.0-pre.2-linux-x86_64.AppImage
   ```
3. You need glibc 2.35 or newer (Ubuntu 22.04, Debian 12, SteamOS 3 or later) and the PipeWire, D-Bus, ALSA and Fontconfig libraries, which most desktop distros already have. Wii remotes use BlueZ.
4. Want a plain folder instead? Download [the tar.gz](https://github.com/martipops/rust-hero/releases/download/v0.1.0-pre.2/rust-hero-0.1.0-pre.2-linux-x86_64.tar.gz) and unpack it. Copy its `share` folder into `~/.local/share/` to add Rust Hero to your app menu:
   ```sh
   cp -r share/. ~/.local/share/
   ```

</details>

## Rust Hero vs Clone Hero

✅ has it · 🟡 planned or partly there · ❌ doesn't have it

| | Rust Hero | Clone Hero |
|---|:---:|:---:|
| Peer-to-peer online: no server to run, no port to open | ✅ | ❌ join a server or host one |
| Search and download charts without leaving the game | ✅ | ❌ |
| Pair a Wii guitar from inside the game, Mac included | ✅ | ❌ |
| Friends list with online status and invites | ✅ | ❌ |
| Players in a lobby send each other the songs they're missing | ✅ | ❌ |
| Online lobby size | ✅ up to 32 peers | ✅ 4 players, plus spectators |
| Drums | 🟡 not playable yet | ✅ |
| Six-fret guitar and bass | 🟡 not playable yet | ✅ |
| Practice with the music at any speed | 🟡 music at 100%, click track at other speeds | ✅ |

<details>
<summary><b>Full comparison</b></summary>

| | Rust Hero | Clone Hero |
|---|:---:|:---:|
| Peer-to-peer online: no server to run, no port to open | ✅ | ❌ join a server or host one |
| Search and download charts without leaving the game | ✅ | ❌ |
| Pair a Wii guitar from inside the game, Mac included | ✅ | ❌ |
| Friends list with online status and invites | ✅ | ❌ |
| Players in a lobby send each other the songs they're missing | ✅ | ❌ |
| Vote on the next song in a lobby, or have the pick rotate automatically | ✅ | ❌ |
| Online lobby size | ✅ up to 32 peers | ✅ 4 players, plus spectators |
| Five-fret guitar, bass, rhythm and keys | ✅ | ✅ |
| `.chart`, `.mid` and `.sng` songs | ✅ | ✅ |
| Local multiplayer on one screen | ✅ | ✅ |
| Password lobbies and spectating | ✅ | ✅ |
| Song speed, modifiers and setlists | ✅ | ✅ |
| Calibration tool | ✅ | ✅ |
| Practice with the music at any speed | 🟡 music at 100%, click track at other speeds | ✅ |
| Drums | 🟡 not playable yet | ✅ |
| Six-fret guitar and bass | 🟡 not playable yet | ✅ |
| Versus mode | 🟡 | ✅ |
| Global leaderboards | 🟡 | ✅ |
| Public server list | 🟡 | ✅ |
| Songs included with the game | 🟡 | ✅ |
| Video backgrounds | 🟡 | ✅ |
| Sync offset for a single song | 🟡 | ✅ |
| Interface languages | 🟡 English only for now | ✅ |

</details>

<sub>Compared with Clone Hero v1.1, checked December 2026. Something wrong or out of date? <a href="https://github.com/martipops/rust-hero/issues">Open an issue</a> and it gets fixed.</sub>

## FAQ

<details>
<summary><b>Is it safe?</b></summary>

martipops made Rust Hero. Windows may warn you because the game is unsigned, and macOS may block it because it hasn't been notarized. Download it from [Releases](https://github.com/martipops/rust-hero/releases) and compare the file's SHA-256 hash with the matching entry in [SHA256SUMS](https://github.com/martipops/rust-hero/releases/download/v0.1.0-pre.2/SHA256SUMS). If they differ, don't run it.

**Browse songs** connects to Chorus Encore and the sites hosting the charts. Online play connects you to other players directly or through a relay. Direct connections expose your IP address to those players. Turn on **Force relay only** before joining to keep it private from them.

</details>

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

No. Rust Hero only reads Clone Hero's song folders, unless you choose one for your downloads under **Settings > Songs**. Then it adds new songs there and never changes what's already in it. Its settings, profiles, scores and song list live in their own folder.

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

Found a security problem? Please don't open an issue. See [SECURITY.md](SECURITY.md).

<p align="center">
  <a href="https://slint.dev/"><img alt="Made with Slint" src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png" height="40"></a>
</p>

<p align="center"><sub>Rust Hero is not affiliated with Clone Hero, Guitar Hero, Rock Band, Activision, Harmonix or Nintendo. Trademarks belong to their owners.</sub></p>
