# One Connect downloads

Official beta downloads for One Connect, a Mac app for running AI coding agents as a team.

## Beta availability

The first beta is being prepared. No download is published yet. When available, installers will appear under [Releases](https://github.com/krishsah01/One-connect-downloads/releases).

## Mac requirements

- Apple Silicon (M1 or newer), macOS 13.5 or later.
- Intel Macs are not included in this beta.
- This beta uses ad-hoc signing and is not notarized by Apple. macOS may block first launch. After attempting to open the app, use **System Settings → Privacy & Security → Open Anyway** if you choose to trust the download. See [Apple’s instructions](https://support.apple.com/en-us/102445).
- Updates for this beta are manual downloads. No automatic-update feed is published here.

## Install and verify

Download the DMG and `SHA256SUMS.txt` from the same release. In Terminal, from the download folder, run `shasum -a 256 -c SHA256SUMS.txt`. Open the DMG and drag One Connect into Applications.

## About this repository

This repository contains installers, checksums, and license notices. Development remains in a private repository. The distributed app includes runtime scripts and third-party components that recipients can inspect; a private development repository does not conceal the contents of the app.

One Connect is distributed under the Apache License 2.0; see [LICENSE](LICENSE), [NOTICE](NOTICE), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
