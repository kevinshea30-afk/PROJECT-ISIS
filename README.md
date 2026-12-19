# PROJECT ISIS

[![License: MIT](https://img.shields.io/github/license/kevinshea30-afk/PROJECT-ISIS)](LICENSE) ![Status: completed](https://img.shields.io/badge/status-completed%20and%20working-brightgreen)

**PROJECT ISIS** is the umbrella name for the hardware and software projects Kev builds together with **Technics**, his
AI assistant. Each project lives in its own repository, is MIT licensed, and has its own documentation, releases and checks.
This repository is only the index.

| Project | What it is | Platform | Status | Links |
|---|---|---|---|---|
| **Solar Warden** | Satellite pass and amateur-radio window tracker for the ESP32-3248S035 "Cheap Yellow Display": next visible ISS and Starlink passes, orbit map, radio windows with Doppler-corrected frequencies, pass alerts | ESP32 (PlatformIO, Arduino) | Completed and working | [Repo](https://github.com/kevinshea30-afk/PROJECT-SOLAR-WARDEN) · [Release v1.1](https://github.com/kevinshea30-afk/PROJECT-SOLAR-WARDEN/releases/tag/v1.1) · [Flashing guide](https://github.com/kevinshea30-afk/PROJECT-SOLAR-WARDEN/blob/main/docs/FLASHING.md) |
| **ISS Pi Kiosk** | A Raspberry Pi Zero 2 W that boots straight into NASA's live ISS video on a 3.5" 480x320 SPI screen: no login, no desktop, self-healing stream | Raspberry Pi OS Lite (Bookworm) | Completed and working | [Repo](https://github.com/kevinshea30-afk/ISS-Pi-Kiosk) · [Install](https://github.com/kevinshea30-afk/ISS-Pi-Kiosk#install) |
| **PEEPER** | Plain-English, read-only diagnostics for anything you plug into a USB port: phones, ESP32 boards, drives, e-readers, SDR dongles and more. Desktop app and command line | Ubuntu 22.04 / 24.04 | Completed and working | [Repo](https://github.com/kevinshea30-afk/PROJECT-PEEPER) · [Release v1.0.0](https://github.com/kevinshea30-afk/PROJECT-PEEPER/releases/tag/v1.0.0) · [Install guide](https://github.com/kevinshea30-afk/PROJECT-PEEPER/blob/main/INSTALL.md) |
| **WHISPER** | Encrypted off-grid LoRa messenger, GPS buddy beacon and SOS beacon for two M5Stack Cardputer-Adv units with the Cap LoRa-1262 / LoRa868: keyboard chat with delivery receipts, distance and direction to your partner, a loud SOS alarm, retro green-phosphor terminal UI | ESP32-S3 (PlatformIO, Arduino) | v1.0.0 released, awaiting hardware test | [Repo](https://github.com/kevinshea30-afk/PROJECT-WHISPER) · [Release v1.0.0](https://github.com/kevinshea30-afk/PROJECT-WHISPER/releases/tag/v1.0.0) · [Install guide](https://github.com/kevinshea30-afk/PROJECT-WHISPER/blob/main/INSTALL.md) |
| **Witch Mountain** | Write and play choose-your-own-adventure gamebooks in the style of the 1980s classics: a library shelf of book covers, a player with an Adventure Sheet, dice tests, inventory and four endings, and a fully customisable builder with a page map and checks. Includes the sample adventure *Beneath Witch Mountain* | Ubuntu 22.04 / 24.04 (Python 3, PyQt5) | Completed and working | [Repo](https://github.com/kevinshea30-afk/PROJECT-WITCH-MOUNTAIN) · [Release v1.0.0](https://github.com/kevinshea30-afk/PROJECT-WITCH-MOUNTAIN/releases/tag/v1.0.0) · [Install guide](https://github.com/kevinshea30-afk/PROJECT-WITCH-MOUNTAIN/blob/main/INSTALL.md) |
| **SATOSHI** | Retro BTC/USD price ticker for the M5Stack M5StickC family (Plus2 / Plus / original): live Bitcoin price in US dollars and 24h change in big seven-segment digits, phosphor green when up and red when down, Wi-Fi setup portal, automatic failover across four price feeds | ESP32 (PlatformIO, Arduino) | v1.0.3 released, verified on M5StickC Plus2 | [Repo](https://github.com/kevinshea30-afk/PROJECT-SATOSHI) · [Release v1.0.3](https://github.com/kevinshea30-afk/PROJECT-SATOSHI/releases/tag/v1.0.3) · [Flashing guide](https://github.com/kevinshea30-afk/PROJECT-SATOSHI#quick-flash-from-the-github-release) |

## About these projects

* **Built to be used.** Each one runs on Kev's own gear; the repositories contain everything needed to build and
  run them yourself, with step-by-step guides written for beginners.
* **Tested.** Solar Warden's pass maths is checked against the `skyfield` astronomy library; PEEPER's `.deb` is
  install-tested in fresh Ubuntu 22.04 and 24.04 systems; the kiosk installer has an automated test; WHISPER's crypto, radio protocol and parsers run 41 unit tests in CI.
* **Privacy.** The code is published without any personal data such as Wi-Fi details, locations or device serial numbers.
  Where a project needs your own settings (like Solar Warden's location), they live in a git-ignored local file.

## Contributing and support

Open issues and pull requests in the repository of the project they concern. Each repository has a
`CONTRIBUTING.md`, a `CODE_OF_CONDUCT.md` and a `SECURITY.md`; security problems should be reported privately through
GitHub's *Report a vulnerability* button on the relevant repository.

## License

[MIT](LICENSE) © 2026 Kevin Shea. The project repositories are MIT licensed too.
