# Keystead releases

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
