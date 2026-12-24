# Security policy

## Reporting a vulnerability

Please don't report security problems in public issues or discussions.

Report them privately through GitHub instead:

1. Go to the [Security tab](https://github.com/martipops/rust-hero/security) of this repository.
2. Click **Report a vulnerability**.
3. Describe the problem, the Rust Hero version and your operating system, and the steps to reproduce it.

Only the maintainer can see these reports. You'll get a reply when it has been looked at, and you're welcome to be credited in the release notes once it's fixed.

## What counts

Things we especially want to hear about:

- Online play: anything that lets another player crash your game, run code, read or write files outside the game's folders, learn your IP address in a lobby you joined with **Hide my IP address** turned on, or join a password lobby without the password.
- Song downloads and song sharing in lobbies: files written outside the download folder, or files that break the game when loaded.
- Song files, packs and settings files that can make the game run code or touch files it shouldn't.
- Diagnostics files that leak personal information they're meant to leave out.

Cheating on scores or crashes from a broken chart are normal bugs. Please use the [bug report form](https://github.com/martipops/rust-hero/issues/new?template=bug_report.yml) for those.

## Supported versions

Only the latest release gets security fixes.
