# aandrew-me/ytDownloader

A modern, cross-platform video and audio downloader for YouTube and hundreds of other sites.

## features

- **Video and audio downloads** from hundreds of sites, including YouTube, Facebook, Instagram, TikTok, and X/Twitter.
- **Format and quality selection** with codec preferences, audio extraction, GIF output, and a compatibility mode for widely supported formats.
- **Batch and playlist downloads** - paste multiple links, download a playlist range, or select individual playlist items.
- **Subscriptions** to automatically check channels and playlists for new uploads, with per-subscription formats and intervals, plus backup and import.
- **Built-in browser** to browse sites and sign in, then download the current page or save its playback using the site's cookies.
- **In-app YouTube search** to find videos without opening a browser.
- **Time ranges, chapter downloads, and subtitles**, including downloading subtitles separately.
- **Batch media compression** with hardware acceleration, quality presets, target file sizes or size percentages, and audio extraction from video.
- **Custom filenames, thumbnail embedding, and additional yt-dlp arguments** for more control over downloads.
- **System or custom proxies**, browser cookies, and Netscape cookie imports.
- **Available on Windows, macOS, and Linux**, with no ads or trackers.

## Screenshots

<img src="./docs/screenshots/download.webp" alt="ytDownloader v5 showing video quality, audio track and estimated download size" />

<details>
<summary>More screenshots</summary>
<img src="./docs/screenshots/playlist.webp" alt="Selecting individual videos and their formats from a playlist" />
<img src="./docs/screenshots/compressor.webp" alt="Three videos queued for compression with the Balanced preset" />
<img src="./docs/screenshots/search.webp" alt="YouTube search results for cinematic travel films" />
<img src="./docs/screenshots/formats.webp" alt="Video quality options from 360p to 2160p with codecs and file sizes" />
<img src="./docs/screenshots/preferences.webp" alt="General preferences for downloads, language and interface zoom" />
</details>

## installation

### Windows 🪟

- **Microsoft Store**

  Install from the [Microsoft Store](https://apps.microsoft.com/detail/9pm2p40txw2s).

- **Installer (`exe` / `msi`)**

  Download [YTDownloader_Win.exe](https://github.com/aandrew-me/ytDownloader/releases/latest/download/YTDownloader_Win.exe) or [YTDownloader_Win.msi](https://github.com/aandrew-me/ytDownloader/releases/latest/download/YTDownloader_Win.msi). The `exe` lets you choose a custom install location; the `msi` does not ask for one. Native Windows ARM64 installers are currently not provided.

  > **Note:** Windows Defender may show a popup saying **Windows Protected Your PC**. Click **More info**, then **Run anyway**.

- **Chocolatey**

  Install from [Chocolatey](https://community.chocolatey.org/packages/ytdownloader):

  ```powershell
  choco install ytdownloader
  ```

- **Scoop**

  Install with [Scoop](https://scoop.sh):

  ```powershell
  scoop install https://raw.githubusercontent.com/aandrew-me/ytDownloader/main/ytdownloader.json
  ```

- **WinGet**

  Install with [WinGet](https://github.com/microsoft/winget-cli):

  ```powershell
  winget install aandrew-me.ytDownloader
  ```

### Linux 🐧

Flatpak is recommended. For ARM processors, install from Flathub.

- **Flatpak**

  ```bash
  flatpak install flathub io.github.aandrew_me.ytdn
  ```

- **AppImage**

  The AppImage works on most Linux distros and supports auto-updates. Download it, make it executable, and run it. See [AppImages](https://appimage.org/) for details, and consider [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher) for system integration.

- **Snapcraft**

  ```bash
  sudo snap install ytdownloader
  ```

### macOS 🍎

- **Download**

  Download [YTDownloader_Mac_arm64.dmg](https://github.com/aandrew-me/ytDownloader/releases/latest/download/YTDownloader_Mac_arm64.dmg) for Apple Silicon or [YTDownloader_Mac_x64.dmg](https://github.com/aandrew-me/ytDownloader/releases/latest/download/YTDownloader_Mac_x64.dmg) for Intel Macs.

- **First launch**

  The app is not signed, so macOS blocks it on first open. Run this in Terminal to clear the quarantine flag:

  ```bash
  sudo xattr -r -d com.apple.quarantine /Applications/YTDownloader.app
  ```

- **yt-dlp**

  Install `yt-dlp` with [Homebrew](https://brew.sh/):

  ```bash
  brew install yt-dlp
  ```

## Internationalization (Localization) 🌍

Translations into other languages are welcome. To update an existing translation or add a new language, submit a pull request with changes to the language files in the `translations/` directory. Include updates to `translations/en.json` for any new translation keys and ensure all language files contain the same keys (`node tests/translations-check.js` validates parity).

### Available languages ✅

Arabic, Basque, Bengali, Chinese (Simplified), Chinese (Traditional), English, Finnish, French, German, Greek, Hindi, Hungarian, Italian, Japanese, Nepali, Persian, Polish, Portuguese (Brazil), Portuguese (Portugal), Russian, Spanish, Turkish, Ukrainian, Vietnamese.

<details>
<summary>Contributors</summary>

Thanks to [nxjosephofficial](https://github.com/nxjosephofficial), [LINUX-SAUNA](https://t.me/linuxsauna), [Proxycon](https://github.com/proxycon), [albanobattistella](https://github.com/albanobattistella), [TheBlueQuasar](https://github.com/TheBlueQuasar), [MrQuerter](https://github.com/MrQuerter), [KotoWhiskas](https://github.com/KotoWhiskas), [André](https://github.com/andre1828), [haggen88](https://github.com/haggen88), [XfedeX](https://github.com/XfedeX), [Jok3r](https://github.com/th3knv), [TitouanReal](https://github.com/TitouanReal), [soredake](https://github.com/soredake), [yoi](https://github.com/thiennguyenqn), [HowlingWerewolf](https://github.com/HowlingWerewolf), [Kum](https://github.com/kum4423), [Mohammed Bakry](https://crowdin.com/profile/m7md_b4kry), [Huang Bingfeng](https://github.com/jackiotyu), [Abhinav](https://github.com/abhixdd), [CodWiz](https://github.com/C0dwiz), [Bovirus](https://gith
