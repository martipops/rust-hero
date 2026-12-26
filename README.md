<p align="center">
  <img src=".github/assets/banner.png" alt="Rust Hero" width="760">
</p>

<p align="center">
  <b>Play your Clone Hero songs, invite friends without hosting a server and download charts in the game.</b>
</p>

<p align="center">
  <a href="https://github.com/martipops/rust-hero/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/martipops/rust-hero?include_prereleases&label=latest&color=b5532a"></a>
</p>

<table>
  <tr>
    <th width="33%">Windows</th>
    <th width="33%">macOS</th>
    <th width="33%">Linux</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://rusthero.net/download/windows"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-b5532a?style=for-the-badge"></a><br>
      <sub>Windows 10 or 11, 64-bit</sub>
    </td>
    <td align="center">
      <a href="https://rusthero.net/download/macos"><img alt="Download for macOS" src="https://img.shields.io/badge/Download-macOS-b5532a?style=for-the-badge"></a><br>
      <sub>macOS 11 or newer, Apple Silicon and Intel</sub>
    </td>
    <td align="center">
      <a href="https://rusthero.net/download/linux"><img alt="Download for Linux" src="https://img.shields.io/badge/Download-Linux-b5532a?style=for-the-badge"></a><br>
      <sub>64-bit, glibc 2.35 or newer</sub>
    </td>
  </tr>
</table>

This early test build supports five-fret parts only. Windows has had the least testing. An earlier version has been installed and played in full screen on a real Windows 11 PC, by three players on Wii guitars. We've tested the installer itself only in Wine, which runs Windows programs on Linux. [Bug reports](#reporting-bugs) are welcome.

[Website](https://rusthero.net) · [Manual](https://rusthero.net/docs) · [Compare with Clone Hero](#rust-hero-vs-clone-hero) · [Is it safe?](#faq) · [Discussions](https://github.com/martipops/rust-hero/discussions)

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
    <td width="50%"><img src=".github/assets/screenshots/08-online-lobby.png" alt="An online lobby with a song vote and facts about the song"></td>
    <td width="50%"><img src=".github/assets/screenshots/09-friends.png" alt="The friends list with an invite and a friend request"></td>
  </tr>
</table>

</details>

<sub>The songs in these screenshots are our own test songs and public-domain classical pieces, and the player names, IDs and scores are made-up demo data.</sub>

## Main features

- **Play with friends.** See who’s online, invite them and vote on the next song.
- **Missing a song? Your friend sends it.** Players in a lobby get the songs they don't have from each other.
- **Get charts in the game.** Search Chorus Encore and download straight into your song list.
- **Pair a Wii guitar** from the game on Windows, macOS and Linux.

## Installation

Pick your system at the top and open the download. The game isn't signed yet, so Windows and macOS warn you the first time.

Steps for [Windows](https://rusthero.net/docs/getting-started#installing-on-windows), [macOS](https://rusthero.net/docs/getting-started#installing-on-macos) and [Linux](https://rusthero.net/docs/getting-started#installing-on-linux), and [what you need to run it](https://rusthero.net/docs/getting-started#system-requirements).

If Clone Hero is installed, Rust Hero finds its songs by itself. You can also download charts in the game.

## Rust Hero vs Clone Hero

✅ has it · 🟡 planned or partly there · ❌ doesn't have it

| | Rust Hero | Clone Hero |
|---|:---:|:---:|
| Peer-to-peer online: no server to run, no port to open | ✅ | ❌ join a server or host one |
| Search and download charts without leaving the game | ✅ | ❌ |
| Pair a Wii guitar from inside the game, Mac included | ✅ | ❌ |
| Friends list with online status and invites | ✅ | ❌ |
| Players in a lobby send each other the songs they're missing | ✅ | ❌ |
| Online lobby size | ✅ up to 32 players | ✅ 4 players, plus spectators |
| Drums | 🟡 not playable yet | ✅ |
| Six-fret guitar and bass | 🟡 not playable yet | ✅ |
| Practice with the music at any speed | ✅ 25% to 200%, at its own pitch | ✅ |

[Full comparison](https://rusthero.net/docs/faq#rust-hero-vs-clone-hero)

<sub>Compared with Clone Hero v1.1, checked December 2026. Something wrong or out of date? <a href="https://github.com/martipops/rust-hero/issues">Open an issue</a> and it gets fixed.</sub>

## FAQ

<details>
<summary><b>Is it safe?</b></summary>

martipops made Rust Hero. Windows may warn you because the game is unsigned, and macOS may block it because it hasn't been notarized. Download it from [Releases](https://github.com/martipops/rust-hero/releases) (or [rusthero.net](https://rusthero.net/releases)) and compare the file's SHA-256 hash with the matching entry in `SHA256SUMS` for that release. If they differ, don't run it.

**Browse songs** connects to Chorus Encore and the sites hosting the charts. Online play connects you to other players directly or through a relay. Direct connections expose your IP address to those players. Turn on **Hide my IP address** before joining to keep it private from them.

</details>

<details>
<summary><b>Is this Clone Hero?</b></summary>

No. Rust Hero is its own game, written from scratch. It reads the same song formats so your library works, and it isn't affiliated with Clone Hero or its developers.

</details>

<details>
<summary><b>Is it free?</b></summary>

Yes. It's free to download, forever. It will never be a paid game.

</details>

<details>
<summary><b>Is it open source?</b></summary>

Not yet. Rust Hero is closed source for its first releases, so there's no code here, just releases, bug reports and discussions. Whether and when that changes hasn't been decided.

</details>

More in the manual: [connecting your guitar](https://rusthero.net/docs/controllers), [playing online](https://rusthero.net/docs/online-multiplayer), [notes and music out of sync](https://rusthero.net/docs/calibration-and-audio) and [all questions](https://rusthero.net/docs/faq).

## Reporting bugs

1. Check the [open issues](https://github.com/martipops/rust-hero/issues) to see if someone already reported it.
2. Save a diagnostics file from **Settings > About > Save diagnostics**. The file leaves out your name and folders.
3. [Open a bug report](https://github.com/martipops/rust-hero/issues/new?template=bug_report.yml) and attach the file.

Found a security problem? Please don't open an issue. See [SECURITY.md](SECURITY.md).

<p align="center">
  <a href="https://slint.dev/"><img alt="Made with Slint" src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png" height="40"></a>
</p>

<p align="center"><sub>Rust Hero is not affiliated with Clone Hero, Guitar Hero, Rock Band, Activision, Harmonix or Nintendo. Trademarks belong to their owners.</sub></p>
