# Keystead releases

> This repository holds the installers of **two separate apps**: Keystead, the password manager (below), and
> **KeyStead Security**, a security app that is still under development: see [KeyStead Security (pre-release)](#keystead-security-pre-release).

Keystead is a personal password manager for Windows that keeps your vault encrypted on your own device.

This repository only hosts the Windows installers. Download them from the
[Releases page](https://github.com/voyagerdelta904/keystead-releases/releases/latest). No source code is published here.

## Which file to download

| File | What it is |
| --- | --- |
| `Keystead_<version>_x64_en-US.msi` | Windows Installer package. Installs for all users (needs admin). Good for managed or repeat installs. |
| `Keystead_<version>_x64-setup.exe` | NSIS setup program. Installs for the current user only, no admin needed. **Pick this one if unsure.** |
| `kst.exe` | Optional command-line tool. Not needed to use the app. |
| `SHA256SUMS.txt` | Checksums for the files above. |

Install only one of the two installers.

## "Windows protected your PC"

The installers are not code-signed, so Microsoft Defender SmartScreen shows
**"Windows protected your PC"** the first time you run one. To continue:

1. Click **More info**.
2. Check that the file name is the one you downloaded from this page.
3. Click **Run anyway**.

Before doing that, check the file's checksum (below) so you know it is the genuine file.

## Check the download (SHA-256)

In PowerShell, in the folder you downloaded to:

```powershell
Get-FileHash .\Keystead_0.2.0_x64-setup.exe -Algorithm SHA256
```

Compare the `Hash` value with the matching line in `SHA256SUMS.txt` from the same release
(case does not matter). If it does not match, delete the file and do not run it.

---

# KeyStead Security (pre-release)

> [!WARNING]
> **KeyStead Security is still under development.** This is a test version (a pre-release), not a finished
> product. It is **not code-signed**, some parts have never run on a real PC, and it comes with **no warranty**.
> It is free, open-source software (GPL-3.0-or-later).
> Please try it in a virtual machine or on a spare PC first, not on a PC you depend on.

KeyStead Security is a security app for Windows 11: malware, vulnerability, network and privacy checks, live
protection that watches for attacks, and "Remove my data", which asks data companies to delete what they hold about
you. It is a different app from the Keystead password manager above.

## Current test version

| | |
|---|---|
| Version | **0.1.170** (build `92d11ff`) |
| File | `KeyStead-Security-0.1.170.msi` (11.0 MB) |
| SHA-256 | `07b8cb112e2781de924abf37fda404ce4132b29dfbcd3a58716710a581921937` |
| Download | the [KeyStead Security 0.1.170 pre-release](https://github.com/voyagerdelta904/keystead-releases/releases/tag/security-v0.1.170) (it is marked "Pre-release", so the "Latest" link on this page stays the password manager's) |

Each build has its own version number: the third part goes up with every change, so a newer installer always
replaces an older one. The version shows in the app under **About**, and in Explorer under the program's
**Properties > Details**.

## What you need

- Windows 11, 64-bit (x64).
- An administrator account to install it (it installs a Windows service that runs in the background).
- An internet connection for the malware fingerprint list, update checks of your other apps, and the news page.
  You can switch all of that off with **Offline mode** on the Settings page.

## Check the download first (SHA-256)

In PowerShell, in the folder you downloaded to:

```powershell
Get-FileHash .\KeyStead-Security-0.1.170.msi -Algorithm SHA256
```

The `Hash` must be exactly `07b8cb112e2781de924abf37fda404ce4132b29dfbcd3a58716710a581921937` (upper or lower case does not matter), which is also the matching line in
`SHA256SUMS` in the same release. If it is different, delete the file and do not run it.

## "Windows protected your PC"

The installer is not code-signed yet, so Microsoft Defender SmartScreen shows **"Windows protected your PC"** the
first time. Check the SHA-256 above first, then:

1. Click **More info**.
2. Check that the file name is `KeyStead-Security-0.1.170.msi`.
3. Click **Run anyway**.

## Before you use it: what to know

- **Live protection starts in Alert mode**: it tells you about attacks and changes nothing by itself. Prevent mode
  (blocking and stopping things on its own) has **never been tested on a real PC**. Please leave it off.
- These parts have **never run on a real PC** yet: Prevent mode, firewall blocks, turning protections ("shields") on
  and off, installing Sysmon, and turning Remote Desktop on or off. Alerts to your phone or email have never been
  sent for real.
- **Remove my data: pressing Start sends real emails** from your own mailbox to many data companies, a few at a time
  over the following days, with your name and the email address you write from. Only press Start if you want that.
  Sending and reading mail has so far been tested only against test servers.
- **Automatic updates do not work yet.** This test version cannot install updates by itself. To get a newer test
  version, download it from this page and run it; it replaces the old one and keeps your settings.
- Your settings, reports and quarantine are kept in `C:\ProgramData\LocalMalwareScanner`. Uninstalling the app does
  not delete that folder.
- To remove the app: **Settings > Apps > Installed apps > KeyStead Security > Uninstall**.

## Report a security problem

Please do not open a public issue for a security problem. Email **security@keystead.net** with the version, your
Windows version and the steps to reproduce it. We reply within 3 working days.

## Credits and licenses

- "Remove my data" is built on [f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) by gary23w
  (MIT license): its list of data companies, its letter texts and its way of tracking requests.
- The licenses of all third-party code are in `THIRD-PARTY.md` (also in each release), installed with the app in
  `C:\Program Files\KeyStead Security`, and shown in the app under **About**. The release also has the full list
  of components (`KeyStead-Security-0.1.170.cdx.json`, CycloneDX format).
- **KeyStead Security is free and open-source software** under the GNU General Public License, version 3 or (at
  your option) any later version (GPL-3.0-or-later). Copyright (C) 2026 KeyStead Security. You may use it for
  anything, share it and change it; if you share it (changed or not), you must pass on the same freedoms and the
  source code. It comes with **no warranty**. The full license is `LICENSE.txt` in each release, and is installed
  with the app in `THIRD-PARTY.md`.
- **Source code:** the installer is published before the source code, which is being prepared for publication on
  GitHub. Until it is public, anyone who has this installer can ask for the complete source code of their version
  at **security@keystead.net**, free of charge.
- The window is built with [Slint](https://slint.dev) (used under its royalty-free license; the app shows the
  "About Slint" credit on its About page).

No source code is published here.
