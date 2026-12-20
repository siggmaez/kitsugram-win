<div align="center">

# 🦊 KitsuGram for Windows

**Unofficial Telegram Desktop with plugins, ghost mode and kept deleted messages**

[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4?logo=windows&logoColor=white)](#install)
[![Source](https://img.shields.io/badge/source-KitsuGram-orange?logo=github)](https://github.com/siggmaez/KitsuGram)
[![License](https://img.shields.io/badge/license-GPL--3.0-lightgrey)](https://github.com/siggmaez/KitsuGram/blob/main/desktop/LICENSE)

[**⬇ Download the latest version**](https://github.com/siggmaez/kitsugram-win/releases/latest) · [Changelog](https://github.com/siggmaez/kitsugram-win/releases) · [Source code](https://github.com/siggmaez/KitsuGram)

</div>

> KitsuGram is an **unofficial** fork of the open-source Telegram Desktop. It is not affiliated with, endorsed by or sponsored by Telegram.

---

## ✨ Features

| | |
|---|---|
| 👻 **Ghost mode** | Hide your online status, typing, read receipts and story/message views. |
| 🗑 **Deleted messages** | Messages deleted by others stay in the chat with a 🗑 mark next to the time and a configurable opacity. |
| 🪟 **Liquid Glass** | Glass look for dialog boxes: blur, refraction, chromatic aberration and highlights (off by default, switch it on in settings). |
| 🎨 **Styles** | Material 3 Expressive, Liquid Glass, Fluent color palettes. |
| 🧩 **Plugins** | JavaScript plugins (QuickJS) with the `kg` API. |
| 📦 **Update from a patch** | Update with a `.tgpcpatch` file: signed, verified, the app restarts into the new version. |
| 🔒 **No telemetry** | Nothing is sent anywhere except to Telegram. |

Open **Settings → KitsuGram features** (and **Plugins**, right below).

## 💻 Install

1. Download `KitsuGram.exe` from [Releases](https://github.com/siggmaez/kitsugram-win/releases/latest) (or the smaller `KitsuGram-windows-x64.zip`).
2. Put it in a folder you can write to and run it. No installer, your data is in `%APPDATA%\KitsuGram`.
3. Sign in with your Telegram account. Windows SmartScreen may warn about an unknown publisher: the file is not code-signed.

Requirements: Windows 10 / 11, 64-bit.

## 🔄 Update with a patch (`.tgpcpatch`)

1. Download the `.tgpcpatch` whose name starts with **your installed version** (`KitsuGram-<from>-to-<to>.tgpcpatch`).
2. Open **Settings → KitsuGram features → Update → Update from a patch** and pick the file.
3. The app checks the release signature and the checksum, writes the new exe next to the old one and restarts. The old one stays as `KitsuGram.exe.old`.

A patch fits only the exact version it was made from. Otherwise take the full exe.

## ⚠ Notes

* These are **debug builds** made by GitHub Actions (the release link does not fit in the free runner memory), so the exe is large (about 600 MB) and patches are big too.
* Styles change colors only and are not remembered after a restart yet.
* Android version: [kitsugram-android](https://github.com/siggmaez/kitsugram-android).

## 📜 License

GPL-3.0 with the OpenSSL exception, like Telegram Desktop. The source of everything here is [github.com/siggmaez/KitsuGram](https://github.com/siggmaez/KitsuGram).
