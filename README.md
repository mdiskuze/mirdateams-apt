# MirdaTeams

Microsoft Teams as an application for Linux. This is the signed apt repository with its packages. It is an unofficial client, not made, approved or supported by Microsoft.

## Installation

Ubuntu 24.04 or newer, Linux Mint 22 or newer, x86_64 only.

1. Download the newest `mirdateams_<version>_amd64.deb` from [`pool`](https://github.com/mdiskuze/mirdateams-apt/tree/main/pool).
2. In Linux Mint open the file and choose Install Package. In Ubuntu run `sudo apt install ./mirdateams_*.deb` in the folder with the file.

The package adds this repository and its key to the system, limited to the package `mirdateams`. Newer versions are then offered by the application. Nothing is installed without your confirmation and your password.

Fingerprint of the signing key: `0735 DEC3 5D60 A927 3199 300C 787A 71C3 3D1F B596`

It can be installed beside other Teams clients. To remove it: `sudo apt remove mirdateams`.

## What it adds

Notification banners with a history, themes, quiet hours and quiet during meetings, settings in one window with help (F1), Czech and English, optional actions of AI over marked text. A window for headsets and microphones which shows what is wrong and repairs it by a button, and a notification when the headset of a call disconnects. The window opens where it was closed (on GNOME with Wayland by a small Shell extension of the package, after the next login).

## What it connects to

Microsoft Teams and the Microsoft sign-in, as the web version does, and this repository when looking for a new version. AI is optional and needs Claude Code installed by you. When you use it, the text it works with is sent to Anthropic.

## What is stored on your computer

The sign-in and settings are in `~/.config/mirdateams/`, the history of notifications is encrypted with a key in the keyring of the system.

## Reporting a problem

Use [Issues](https://github.com/mdiskuze/mirdateams-apt/issues) or "Report a problem" in the application. Issues are public: do not put messages, names, addresses or the log there. Report a security flaw privately with [Report a vulnerability](https://github.com/mdiskuze/mirdateams-apt/security/advisories/new).

It comes without any warranty.

## Licence

Contains modified code of the project [teams-for-linux](https://github.com/IsmaelMartinez/teams-for-linux) (Ismael Martinez), GPL-3.0-or-later.
