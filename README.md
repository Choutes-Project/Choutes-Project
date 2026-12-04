<p align="center">
  <img src="assets/banner.png" alt="Choutes Project: Linux for gaming and everyday computing" width="100%">
</p>

<p align="center">
  <a href="https://choutes.com/download.html"><b>Download</b></a> &nbsp;&middot;&nbsp;
  <a href="https://help.choutes.com"><b>Help Center</b></a> &nbsp;&middot;&nbsp;
  <a href="https://discord.gg/nYdsKv7Fra"><b>Discord</b></a> &nbsp;&middot;&nbsp;
  <a href="https://blog.choutes.com"><b>News</b></a> &nbsp;&middot;&nbsp;
  <a href="https://www.tiktok.com/@choutes"><b>TikTok</b></a> &nbsp;&middot;&nbsp;
  <a href="https://sociabuzz.com/choutesproject/tribe"><b>Donate</b></a>
</p>

<p align="center">
  <a href="https://github.com/Choutes-Project/Choutes-Project/releases/latest"><img src="https://img.shields.io/github/v/release/Choutes-Project/Choutes-Project?style=flat-square&label=release&color=6D3BEB&labelColor=1A1240" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/based%20on-Arch%20Linux-6D3BEB?style=flat-square&labelColor=1A1240" alt="Based on Arch Linux">
  <img src="https://img.shields.io/badge/desktop-KDE%20Plasma-6D3BEB?style=flat-square&labelColor=1A1240" alt="KDE Plasma">
</p>

## What is Choutes Project?

**Choutes Project** is an operating system for desktop and laptop computers, made for gaming and everyday computing. It is built on Arch Linux, with the KDE Plasma desktop set up and themed for it, and comes with the drivers, Steam, and the applications most people need, ready from the first start. It is free to download and use.

## Highlights

| | |
| --- | --- |
| **An installer that brings everything up to date** | The main applications come with the installation image; the installer brings the newest updates and the Choutes Project kernel for your processor from the internet, and installs the other applications now or after the installation. GRUB or systemd-boot. |
| **Its own kernels** | `linux-choutesproject` for processors with x86-64-v3, and `linux-choutesproject-lts` for every processor. The Choutes Project kernel always starts first; Kernel Manager adds the kernels of Arch Linux next to it. |
| **Its own mirror** | Updates come from [repo.choutes.com](https://repo.choutes.com): the signed Choutes Project packages and the Arch Linux packages of the tested date, with GitHub and the Arch Linux Archive as the fallback. |
| **Software** | Thousands of applications and games from Flathub and the AUR, and the updates of the whole system in one place, with categories, ratings, an install queue, and updates that can be paused for up to a month. |
| **Drivers** | Finds the drivers for graphics, network, sound, printers, and game controllers, and installs them in one click. Choutes Project is made for AMD and Intel graphics. |
| **Made for games** | Steam and Proton run Windows games out of the box. Gaming mode turns on by itself when a game starts, and Game Center brings your games, launchers, Proton versions, and the performance overlay together. |
| **Updates you can trust** | Every package of Choutes Project is signed, and the Arch Linux packages come from one fixed, tested date. Restore Points go back to the system before a change. |
| **Welcome, Cleaner, System Health, and Task Manager** | Welcome is the home of the computer; Cleaner removes old packages, caches, and logs once a week by itself; System Health checks the disks, updates, services, and more; Mission Center opens with Ctrl+Shift+Esc. |
| **Windows programs** | Windows App Support opens .exe and .msi files with Wine, and games with Proton. |
| **The Choutes Project look** | Choutes Dark or Choutes Light with the accent colour you like, the Choutes cursors, wallpapers that change by themselves, and the official Choutes Project logo from the boot menu to the desktop. |

<p align="center">
  <img src="assets/screenshots/desktop.jpg" alt="The Choutes Project desktop" width="100%">
</p>

## What's new in 2026.11.28

- **The installer:** the main applications on the image (ProtonPlus, Faugus Launcher, Flatseal, Haruna, Gwenview, Okular, KCalc, and Mission Center); the other applications now or after the installation; a page for the kernel; GRUB or systemd-boot; reliable Wi-Fi, also with USB adapters.
- **The Choutes Project kernel** is installed by the installer and starts first. With one kernel the boot menu stays hidden; with several kernels it is shown for 5 seconds.
- **repo.choutes.com:** the own mirror of Choutes Project, for every installation and every update.
- **Software:** a new design, a large card for every application, and categories that are never empty.
- **Kernel Manager:** the kernels of Arch Linux next to the Choutes Project kernel.
- **The look:** the official logo everywhere, the Choutes cursors, Breeze window decorations in the Choutes Project colours, and wallpapers that change by themselves.
- **Reset System** is no longer an application: Restore Points takes the system back, and a fresh start is a new installation.

Computers that already run Choutes Project receive these updates in Software; there is no need to install again. Computers with 2026.11.14 run `sudo /usr/lib/choutes/system-update choutes choutes-release` once, then update in Software. Read the [release notes](https://github.com/Choutes-Project/Choutes-Project/releases/tag/2026.11.28) and the [News & Updates](https://blog.choutes.com) page.

<table>
  <tr>
    <td><img src="assets/screenshots/installer-kernel.jpg" alt="The installer: the kernel"></td>
    <td><img src="assets/screenshots/installer.jpg" alt="The installer: boot loader and applications"></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/boot-menu.jpg" alt="The boot menu"></td>
    <td><img src="assets/screenshots/login.jpg" alt="The login screen"></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/welcome.jpg" alt="Welcome"></td>
    <td><img src="assets/screenshots/software.jpg" alt="Software"></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/game-center.jpg" alt="Game Center"></td>
    <td><img src="assets/screenshots/drivers.jpg" alt="Drivers"></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/kernel.jpg" alt="Kernel Manager"></td>
    <td><img src="assets/screenshots/task-manager.jpg" alt="Task Manager"></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/desktop-light.jpg" alt="The light look"></td>
    <td><img src="assets/screenshots/fastfetch.jpg" alt="Fastfetch in Konsole"></td>
  </tr>
</table>

## Download

Download Choutes Project only from **[choutes.com](https://choutes.com/download.html)**, or from the official folders of version 2026.11.28:

| Server | Link |
| --- | --- |
| SourceForge | [choutes-project / 2026.11.28](https://sourceforge.net/projects/choutes-project/files/2026.11.28/) |
| MediaFire | [2026.11.28](https://www.mediafire.com/folder/1qqgrrjvliosa/2026.11.28) |
| Google Drive | [2026.11.28](https://drive.google.com/drive/folders/1BNFvrvDOujTtSnHewXNxzLM-Vs-Wb8xk?usp=sharing) |
| Gofile | [2026.11.28](https://gofile.io/d/NGnK4SdR) |
| MEGA | [2026.11.28](https://mega.nz/folder/F7YyBRLC#5RSZS8GakhKJhAvc_2W2CA) |

| Image | Size | SHA-256 |
| --- | --- | --- |
| `choutes-project-2026.11.28-stable-x86_64.iso` | 4.8 GB | `b9541a4c698d68a2d4f10db4035c3152d77dcbc9a42f83eb468547bd8c680549` |

Check the SHA-256 checksum before you write the image to a USB drive; the [Help Center](https://help.choutes.com/download.html) explains how, and how to [create a USB installation drive](https://help.choutes.com/usb.html). The installation needs an internet connection.

A new version arrives on installed computers as a normal update in Software: there is no need to download or install Choutes Project again.

## System requirements

| | Minimum | Recommended |
| --- | --- | --- |
| Processor | 64-bit (x86-64) with 2 cores | 4 cores or more with x86-64-v3: Intel Core i5 8th generation, AMD Ryzen 5 2000 series, or newer |
| Memory | 4 GB | 8 GB; 16 GB for recent games |
| Storage | 40 GB | 250 GB or more on an SSD |
| Graphics | AMD or Intel with OpenGL 3.3: Intel HD Graphics 2000, AMD Radeon HD 5000, or newer | Vulkan 1.3: AMD Radeon RX 400 series, Intel Iris Xe or Arc, or newer |
| Display | 1366 &times; 768 | 1920 &times; 1080 or more |
| Internet | Needed for the installation (Wi-Fi or a network cable) | Broadband, for the installation, updates, and Software |
| Firmware | UEFI or BIOS, Secure Boot turned off | UEFI |
| Installation medium | USB drive of 8 GB | USB 3 drive of 16 GB |

Processors with x86-64-v3 (Intel Core 4th generation, AMD Ryzen, and newer) can use the modern Choutes Project kernel; every processor can use the Choutes Project LTS kernel. NVIDIA graphics are not supported: there is no NVIDIA driver, and a computer with only NVIDIA graphics cannot be installed. Laptops with Intel or AMD graphics and an extra NVIDIA chip use their Intel or AMD graphics.

More in the Help Center: [System requirements](https://help.choutes.com/system-requirements.html).

## Help and feedback

| | |
| --- | --- |
| **Questions and help** | The [Help Center](https://help.choutes.com) and the [Discord server](https://discord.gg/nYdsKv7Fra) |
| **Bug reports** | The #bug-reports channel on the [Discord server](https://discord.gg/nYdsKv7Fra) is the fastest; [GitHub issues](https://github.com/Choutes-Project/Choutes-Project/issues/new?template=bug_report.yml) work too |
| **Reviews** | [Write a review on SourceForge](https://sourceforge.net/projects/choutes-project/reviews/) |
| **Suggestions** | [Suggest an idea](https://github.com/Choutes-Project/Choutes-Project/issues/new?template=suggestion.yml) |
| **Security problems** | Report them privately, as described in the [security policy](https://github.com/Choutes-Project/.github/blob/main/SECURITY.md) |
| **Contact** | [admin@choutes.com](mailto:admin@choutes.com) |

## Support Choutes Project

<img src="assets/mascot-wave.svg" alt="" width="56" align="right">

Choutes Project is an independent project, and it is free and stays free. A donation is a way to say thank you: it gives me more time for new features and fixes, and for testing on more hardware. [Donate through Sociabuzz](https://sociabuzz.com/choutesproject/tribe), or help other users on the [Discord server](https://discord.gg/nYdsKv7Fra) and tell your friends about Choutes Project.

## Repositories

| Repository | Contents |
| --- | --- |
| [packages](https://github.com/Choutes-Project/packages) | The signed pacman repository of Choutes Project, also on the mirror [repo.choutes.com](https://repo.choutes.com) |
| [.github](https://github.com/Choutes-Project/.github) | Brand assets and the default community files |

## License

Every program in Choutes Project keeps the licence of its authors; the Linux kernel, for example, is licensed under the GNU GPL version 2. The packages made by Choutes Project are licensed under the GNU General Public License, version 3 or later. The Choutes Project name, logo, and artwork are not covered by that licence. Read the [Terms of Use](https://choutes.com/terms.html) for the details.

---

<sub>&copy; 2026 Choutes Project. The Choutes Project name, its logo, and its stick figure are trademarks of Choutes Project.<br>
Linux&reg; is the registered trademark of Linus Torvalds in the U.S. and other countries. Choutes Project is built on Arch Linux and is not affiliated with or endorsed by the Arch Linux project. KDE&reg; is a registered trademark of KDE e.V. Other names and logos belong to their owners.<br>
Choutes Project is free and shows no advertising; it is kept alive by donations from its users. <a href="https://choutes.com/terms.html">Terms of Use</a> &middot; <a href="https://choutes.com/privacy.html">Privacy Policy</a> &middot; <a href="https://choutes.com/cookies.html">Cookie Policy</a></sub>
