# Walk Nanshan

Explore Shenzhen’s Nanshan District on foot or by car. Start on Keyuan South Road at dusk, follow the waterfront along Shenzhen Bay, or walk through the south gate of Nantou Ancient City.

**Free single-player demo** · Offline play · [v0.27.2 release notes](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/tag/v0.27.2)

## Download v0.27.2

| Edition | Files to download | Download | On disk |
| :-- | :-- | --: | --: |
| **Windows HD Lite** | **[Download game ZIP](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Windows-HD-x64.zip)** | 1.36 GB | 1.55 GB |
| **Windows HD Full** | [Same game ZIP](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Windows-HD-x64.zip) + [Photos 1](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Gallery-1.zip) · [Photos 2](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Gallery-2.zip) · [Photos 3](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Gallery-3.zip) | 5.76 GB | 5.95 GB |
| **Windows Classic** | [Classic ZIP](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Windows-x64.zip) | 176 MB | 369 MB |
| **macOS 4K** | [Part 1](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-4K-v0.27.2-macOS-arm64.dmg) · [Part 2](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-4K-v0.27.2-macOS-arm64.002.dmgpart) · [Part 3](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-4K-v0.27.2-macOS-arm64.003.dmgpart) | 5.91 GB | 10.03 GB |

**Start with HD Lite for Windows.** Lite and Full have the same high-detail city, driving and walking routes. Full adds 900 offline street photographs. You can add the photos later without downloading the game again.

Both Windows builds require 64-bit Windows 10 or 11 (x64) and WebGL 2 support. The Mac build requires macOS 14 or later on Apple silicon. All editions use a Simplified Chinese interface.

[Installation](#installation) · [Controls](#controls) · [SHA-256 checksums](#verify-your-download)

![Keyuan South Road at dusk in Windows HD Lite](images/keyuan-hd.jpg)

*Keyuan South Road in Windows HD Lite. No photo packs are needed for this scene.*

## Inside the HD edition

The Windows HD build uses the detailed city geometry, vegetation and surface textures from macOS 4K. It loads nearby sections as you move through Nanshan. Explore 51 destinations, choose from 12 walking routes, or drive through the district as the weather and daylight change.

Windows uses WebGL 2 and macOS uses Metal for the native scene. Both support rendering at up to 3840 × 2160. Lighting, reflections, distant detail, traffic and collisions can differ between platforms.

<details>
<summary>View more Windows HD scenes</summary>

![Driving along Keyuan South Road](images/keyuan-drive.jpg)

![The south gate of Nantou Ancient City](images/nantou-hd.jpg)

</details>

## Installation

### Windows HD Lite

1. Download the [HD game ZIP](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Windows-HD-x64.zip). Right-click it, choose **Extract All**, and open the extracted folder.
2. Launch **`Walk Nanshan.exe`**. Keep the `data` and `resources` folders and all DLLs alongside the executable.
3. Click the scene to look around. **V** switches between HD and Classic scenery. Press `/` to open the controls, then click **Graphics quality** (`画质`) to cycle through the presets.

### Windows HD Full

Install HD Lite first. Then choose **one** of the following methods.

- **In the game**, press **L**, open **Manage gallery** (`管理图库`) and choose **Confirm download** (`确认下载`). A complete gallery requires 4.41 GB of additional space. The game saves the packs next to the executable. Use a folder you can write to.
- **For offline installation**, download [Photos 1](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Gallery-1.zip) · [Photos 2](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Gallery-2.zip) · [Photos 3](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Gallery-3.zip). Place the three unopened ZIP files beside `Walk Nanshan.exe`. Keep the original filenames. Do not extract the photo packs.

Press **L** and select **Refresh** (`刷新`). A count of **900 / 900** confirms that all packs are present. Each pack works independently and contains 300 photographs. To return to Lite, close the game and move the photo ZIPs out of the game folder.

<details>
<summary>Example folder for a complete Windows installation</summary>

```text
Walk-Nanshan-v0.27.2-Windows-HD-x64/
  Walk Nanshan.exe
  data/
  resources/
  Walk-Nanshan-v0.27.2-Gallery-1.zip
  Walk-Nanshan-v0.27.2-Gallery-2.zip
  Walk-Nanshan-v0.27.2-Gallery-3.zip
  … other files from the game ZIP
```

</details>

### Windows Classic

For a smaller download, extract the [original Classic ZIP](https://github.com/jiaqihu670-max/Walk-Nanshan/releases/download/v0.27.2/Walk-Nanshan-v0.27.2-Windows-x64.zip) and run `Walk Nanshan.exe`. This earlier build uses simpler scenery and cannot open the HD photo packs. To upgrade, install the HD game in its own folder.

Both Windows builds are unsigned. GitHub’s automatic “Source code” archives contain repository files only. Use the game downloads above.

### macOS 4K

1. Allow **18 GB of free space** for the disk image and app. Save all three parts to the same folder with their original filenames.
2. Open **Part 1** (`.dmg`). macOS reads the two `.dmgpart` files automatically. If the image fails to open, check for missing parts or duplicate filename suffixes such as `(1)`.
3. Drag **`漫步南山 · 全境 4K`** to **Applications**. Once copying finishes, eject the disk image and launch the app from Applications.

This build has a local signature and has not been notarized by Apple. See [Apple’s guide to opening downloaded apps](https://support.apple.com/en-us/102445) for details.

## Controls

| Action | Key |
| :-- | :-- |
| Walk or run | **W A S D** · Hold **Shift** to run |
| Open the map | **M** |
| Enter or exit a car near a road | **E** |
| Accelerate, steer, slow down or reverse | **W**, **A / D**, **S** |
| Brake or switch camera | **Space** to brake, **X** to switch views |
| Change weather or time of day | **G** for weather, **T** for time |
| Save a screenshot | **P** |
| Return to Keyuan South Road on foot | **R** |

**Windows HD** — Press **L** to open the gallery. With Photos 1 installed, search for `#8191` and press **Enter**. When the photo loads, press **C** to visit the same viewpoint in 3D. Press **C** again to dismiss the photo. Some camera positions are approximate.

**Windows** — **Esc** releases the mouse. Screenshots are saved in `Pictures/漫步南山`.

**macOS** — **Esc** pauses the native game. Press **V** to switch between the native and Classic modes. Use native mode to drive.

## Verify your downloads

Compare each file’s SHA-256 hash with the corresponding entry below. If a hash differs or security software reports malware, do not run the game.

<details>
<summary>Windows · HD game, optional photo packs and Classic</summary>

Run this PowerShell command in each folder containing your downloaded ZIP files.

```powershell
Get-FileHash -Algorithm SHA256 .\Walk-Nanshan-v0.27.2-*.zip
```

```text
d0e62a60fb7fe00124bf8b3dc7e13c166a588ae4aa1771c12dde27948e9fd64d  Walk-Nanshan-v0.27.2-Windows-HD-x64.zip
c5a0e939ecfaa191b35ed4772ca9289a41bdec22cae092385710cbfdcaa6b5e2  Walk-Nanshan-v0.27.2-Gallery-1.zip
c938abc050b6920ed470695d3773d721b963d2d572b913e6327a6950a6db0a5f  Walk-Nanshan-v0.27.2-Gallery-2.zip
15116a4634498fcf5fd06350df9d4a857dcc8c1a1172474a867b0ea87640248a  Walk-Nanshan-v0.27.2-Gallery-3.zip
c5d326b1c18223b6bf2af10f08dcb161be4eaadad393ab60db4ee47706151e13  Walk-Nanshan-v0.27.2-Windows-x64.zip
```

</details>

<details>
<summary>macOS · All three disk image files</summary>

Run this command in Terminal from the folder containing the three parts.

```sh
shasum -a 256 Walk-Nanshan-4K-v0.27.2-macOS-arm64*.dmg*
```

```text
c505eb800fc02c0a4103081e5cd1cb6b2a7e807a0ee94d571bbc1d4131f48095  Walk-Nanshan-4K-v0.27.2-macOS-arm64.dmg
3c6c7770bb83a4dbc2ce01cf64411f66def2b1432cd1f632b565964341039eba  Walk-Nanshan-4K-v0.27.2-macOS-arm64.002.dmgpart
08ae7028e39d169d70b398456fbb44619de6b59495be228b48dad8bbed86d9b4  Walk-Nanshan-4K-v0.27.2-macOS-arm64.003.dmgpart
```

</details>

## Project information

This repository hosts the downloads, documentation and [Windows verification workflow](.github/workflows/windows-hd.yml). Development sources are maintained separately. Gameplay works offline. Downloading the optional packs and opening external map links require an internet connection.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Each build includes its data and asset credits. The Windows HD photo index lists the source, photographer and license for each image. Streets and traffic are simulated. Do not use the game for real-world navigation.
