# Woky Desktop — Installers

[![Latest release](https://img.shields.io/github/v/release/getwoky/installer?label=latest&color=1c2432)](https://github.com/getwoky/installer/releases/latest)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows-1c2432)
![Status](https://img.shields.io/badge/status-BETA-orange)

This repository is the official distribution channel for **Woky Desktop**, the
desktop app of [Woky](https://woky.dev) for macOS and Windows.

It holds the installers and the place to report problems. The source code of
Woky is not published here.

> [!IMPORTANT]
> **Woky Desktop is in BETA and its installers are not signed yet.**
> macOS and Windows show a warning the first time you open Woky. This is
> expected: verify the file's checksum, then follow the authorization steps for
> your system below. You only do this once.

---

## Contents

- [Download](#download)
- [Which file do I need?](#which-file-do-i-need)
- [Install on macOS](#install-on-macos)
- [Install on Windows](#install-on-windows)
- [Verify your download](#verify-your-download)
- [Report an issue](#report-an-issue)
- [Support](#support)

---

## Download

Every version is published on the
**[Releases page](https://github.com/getwoky/installer/releases)**. The latest
version is always at
**[releases/latest](https://github.com/getwoky/installer/releases/latest)**.

Current version: **0.3.2**

| System  | Processor                          | File                                                                                                                   |
|---------|------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| macOS   | Apple Silicon (M1, M2, M3, M4)     | [`Woky_0.3.2_aarch64.dmg`](https://github.com/getwoky/installer/releases/download/v0.3.2/Woky_0.3.2_aarch64.dmg)         |
| macOS   | Intel                              | [`Woky_0.3.2_x64.dmg`](https://github.com/getwoky/installer/releases/download/v0.3.2/Woky_0.3.2_x64.dmg)                 |
| Windows | x64 (Intel or AMD, most computers) | [`Woky_0.3.2_x64-setup.exe`](https://github.com/getwoky/installer/releases/download/v0.3.2/Woky_0.3.2_x64-setup.exe)     |
| Windows | ARM64 (e.g. Surface Pro X, Copilot+ PCs) | [`Woky_0.3.2_arm64-setup.exe`](https://github.com/getwoky/installer/releases/download/v0.3.2/Woky_0.3.2_arm64-setup.exe) |

Each release also includes a `SHA256SUMS.txt` file with the checksum of every
installer.

> Linux builds are not available yet.

## Which file do I need?

**On a Mac:** open the Apple menu and choose **About This Mac**.

- If **Chip** shows Apple (M1, M2, M3, M4…), download **Apple Silicon** (`aarch64`).
- If **Processor** shows Intel, download **Intel** (`x64`).

**On Windows:** open **Settings → System → About** and look at **System type**.

- For an x64-based processor (most computers), download **x64**.
- For an ARM-based processor, download **ARM64**.

## Install on macOS

1. Open the downloaded `.dmg` file.
2. Drag **Woky** into the **Applications** folder.
3. Open Woky from Applications. The first time, macOS blocks it because the app
   is not notarized by Apple yet. Authorize it once:

**macOS 15 or later**

1. Open Woky from the Applications folder. macOS shows a message saying it
   could not verify the app. Close the message.
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the **Security** section. Next to the message about Woky,
   click **Open Anyway**.
4. Confirm with your password or Touch ID, then click **Open**.

**macOS 14 or earlier**

1. Open the Applications folder.
2. Right-click (or Control-click) **Woky** and choose **Open**.
3. In the dialog that appears, click **Open**.

<details>
<summary><strong>If your Mac still refuses to open Woky</strong></summary>

Open Terminal, run this command, then open Woky again:

```sh
xattr -cr /Applications/Woky.app
```

It removes the quarantine flag that macOS adds to files downloaded from the
internet. Only run it for a file you downloaded from this repository and
verified.

</details>

After you authorize Woky, it opens like any other app.

## Install on Windows

1. Double-click the downloaded setup file.
2. The installer is not signed yet, so Microsoft Defender SmartScreen shows
   **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. Follow the installer until it finishes.

Your browser may also warn that the file is not commonly downloaded. Choose the
option to keep it (the wording varies by browser).

<details>
<summary><strong>If "Run anyway" does not appear</strong></summary>

1. Right-click the setup file and choose **Properties**.
2. On the **General** tab, check **Unblock** at the bottom, then click **OK**.
3. Double-click the setup file again.

</details>

## Verify your download

Each installer has a SHA-256 checksum. Compute it on your computer and compare
it with the value in the release's `SHA256SUMS.txt` before you open the file.

**macOS**

```sh
shasum -a 256 ~/Downloads/Woky_0.3.2_aarch64.dmg
```

**Windows (PowerShell)**

```powershell
Get-FileHash "$HOME\Downloads\Woky_0.3.2_x64-setup.exe" -Algorithm SHA256
```

The two values must be identical. If they differ, delete the file and download
it again.

Checksums for version 0.3.2:

| File                         | SHA-256                                                            |
|------------------------------|--------------------------------------------------------------------|
| `Woky_0.3.2_aarch64.dmg`     | `b37404a9d01ac173261753b73b3e112753e3adbd29587b248d885222efc2bf57` |
| `Woky_0.3.2_x64.dmg`         | `882fe370d180454489538400b1bfb26d6826238edcce35acb74a7f4995168572` |
| `Woky_0.3.2_x64-setup.exe`   | `193ace9f941bccf1ca3b14b50ece9c577fc65644e81277b50e5860a098375326` |
| `Woky_0.3.2_arm64-setup.exe` | `e8f6bfd2f1b840141b2a6faecc92b988ba8880fe67ce1011b23dc98be667f4e6` |

## Report an issue

Found a bug, an installation problem, or anything that does not work as
expected in Woky Desktop? **Please
[open an issue](https://github.com/getwoky/installer/issues/new/choose) in this
repository.** Every report about Woky Desktop is welcome here, not only problems
with the installers.

Before you open one, check the
[existing issues](https://github.com/getwoky/installer/issues) in case it has
already been reported. If it has, add a comment or a 👍 to it.

A good report includes:

- **Woky version**, for example `0.3.2`.
- **System and version**, for example macOS 15.2 or Windows 11 24H2.
- **Processor**: Apple Silicon or Intel on macOS, x64 or ARM64 on Windows.
- **What you did**, step by step.
- **What you expected** and **what happened instead**.
- The exact text of any error message, and screenshots if they help.

> [!WARNING]
> Issues are public. Never include passwords, license keys, access tokens or
> any other private data in an issue or a screenshot.

**Security vulnerabilities** must not be reported in a public issue. Write to
[info@woky.dev](mailto:info@woky.dev) instead.

## Support

- Website: [woky.dev](https://woky.dev)
- Email: [info@woky.dev](mailto:info@woky.dev)
