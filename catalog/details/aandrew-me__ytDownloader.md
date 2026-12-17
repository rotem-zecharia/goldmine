# aandrew-me/ytDownloader

A modern, cross-platform video and audio downloader for YouTube and hundreds of other sites.

## features

- **Video and audio downloads** from hundreds of sites, including YouTube, Facebook, Instagram, TikTok, and X/Twitter.
- **Format and quality selection** with codec preferences, audio extraction, and a compatibility mode for widely supported formats.
- **Batch and playlist downloads** - paste multiple links, download a playlist range, or select individual playlist items.
- **In-app YouTube search** to find videos without opening a browser.
- **Time ranges, chapter downloads, and subtitles**, including downloading subtitles separately.
- **Batch media compression** with hardware acceleration, quality presets, target file sizes or size percentages, and audio extraction from video.
- **Custom filenames, thumbnail embedding, and additional yt-dlp arguments** for more control over downloads.
- **System or custom proxies**, browser cookies, and Netscape cookie imports.
- **Available on Windows, macOS, and Linux**, with no ads or trackers.

## Screenshots
<img width="3840" height="2880" alt="screenshot-studio-1796304208788" src="https://github.com/user-attachments/assets/1a8fb163-0736-4dd5-8788-30ebd33cf4c5" />

<!-- <img width="3198" height="1562" alt="ss-homepage" src="https://github.com/user-attachments/assets/89d484b0-9413-416c-9c3b-e322f6d93ca8" /> -->
<details>
<summary>More screenshots</summary>
<!-- <img width="2672" height="1944" alt="ss-playlist" src="https://github.com/user-attachments/assets/00717c5b-39c3-4c47-a51c-855fa9d85673" />
<img width="2456" height="1952" alt="ss-compressor" src="https://github.com/user-attachments/assets/b7907b1a-be3d-4910-b210-ddae9e4c215a" />
<img width="2906" height="1804" alt="ss-settings" src="https://github.com/user-attachments/assets/cab933db-a591-4483-9ddc-8ff6cb3a94b9" /> -->
<img width="2696" height="2022" alt="playlist" src="https://github.com/user-attachments/assets/fb6abaea-3122-4243-953a-fd5a3c6c3cf7" />
<img width="2440" height="1830" alt="compressor" src="https://github.com/user-attachments/assets/3abc14ed-ddec-4a57-abaa-90d5439fa4a4" />
<img width="2304" height="1728" alt="search" src="https://github.com/user-attachments/assets/07f9c422-72b8-4d08-8d02-d8fb2666b1a9" />
<img width="2440" height="1830" alt="formats" src="https://github.com/user-attachments/assets/accc43cc-b4f1-4ec0-a223-4c701a400551" />
<img width="2216" height="1662" alt="settings" src="https://github.com/user-attachments/assets/5ab0e515-ec35-4771-8882-a5a03fc4abe9" />
</details>

## installation

## Windows 🪟
- **Microsoft Store**

    Download app from [Microsoft Store](https://apps.microsoft.com/detail/9pm2p40txw2s).

- **Traditional way**

    Download and install the exe or msi file. Exe file lets you choose custom download location, msi file doesn't ask for location. Windows defender may show a popup saying **Windows Protected Your PC**. Just click on **More info** and click on **Run Anyway**

- **Chocolatey**
  App can be installed from [Chocolatey](https://community.chocolatey.org/packages/ytdownloader) using the following command
    ```
    choco install ytdownloader
    ```
- **Scoop**
  App can be installed with [Scoop](https://scoop.sh) using the following command
    ```
    scoop install https://raw.githubusercontent.com/aandrew-me/ytDownloader/main/ytdownloader.json
    ```
- **Winget**

    App can be installed with [Winget](https://github.com/microsoft/winget-cli) using the following command

    ```
    winget install aandrew-me.ytDownloader
    ```

## Linux 🐧

Linux has several options available - Flatpak, AppImage and Snap.
Flatpak is recommended. For arm processors, download from flathub.

- ### AppImage

    **AppImage** format is supported on most Linux distros and has Auto-Update support.
    It just needs to be executed after downloading. See more about [AppImages here](https://appimage.org/).

    [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher) is recommended for integrating AppImages.

- ### Flatpak
    ```
    flatpak install flathub io.github.aandrew_me.ytdn
    ```
- ### Snapcraft
    ```
    sudo snap install ytdownloader
    ```

## macOS 🍎

Since the app is not signed, when you will try to open the app, macOS will not allow you to open it.

You need to open terminal and execute:

```
sudo xattr -r -d com.apple.quarantine /Applications/YTDownloader.app
```

You will also need to install `yt-dlp` with [homebrew](https://brew.sh/)

```
brew install yt-dlp
```

## Internationalization (Localization) 🌍

Translations into other languages are welcome. To update an existing translation or add a new language, submit a pull request with the changes to the language files in the `translations/` directory. Please include updates to `translations/en.json` for any new translation keys and ensure all language files contain the same keys.

### ✅ Available languages

| Name                | Status |
| ------------------- | ------ |
| Arabic              | ✔️     |
| Basque              | ✔️     |
| Bengali             | ✔️     |
| English             | ✔️     |
| Chinese Simplified  | ✔️     |
| Chinese Traditional | ✔️     |
| Finnish             | ✔️     |
| Hindi               | ✔️     |
| French              | ✔️     |
| Nepali              | ✔️     |
| German              | ✔️     |
| Greek               | ✔️     |
| Hungarian           | ✔️     |
| Italian             | ✔️     |
| Japanese            | ✔️     |
| Persian             | ✔️     |
| Polish              | ✔️     |
| Portuguese (Brazil) | ✔️     |
| Russian             | ✔️     |
| Spanish             | ✔️     |
| Turkish             | ✔️     |
| Ukrainian           | ✔️     |
| Vietnamese          | ✔️     |

Thanks to [nxjosephofficial](https://github.com/nxjosephofficial), [LINUX-SAUNA](https://t.me/linuxsauna), [Proxycon](https://github.com/proxycon), [albanobattistella](https://github.com/albanobattistella), [TheBlueQuasar](https://github.com/TheBlueQuasar), [MrQuerter](https://github.com/MrQuerter), [KotoWhiskas](https://github.com/KotoWhiskas), [André](https://github.com/andre1828), [haggen88](https://github.com/haggen88), [XfedeX](https://github.com/XfedeX), [Jok3r](https://github.com/th3knv), [TitouanReal](https://github.com/TitouanReal), [soredake](https://github.com/soredake), [yoi](https://github.com/thiennguyenqn), [HowlingWerewolf](https://github.com/HowlingWerewolf), [Kum](https://github.com/kum4423), [Mohammed Bakry](https://crowdin.com/profile/m7md_b4kry), [Huang Bingfeng](https://github.com/jackioty
