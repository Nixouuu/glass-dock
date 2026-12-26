<div align="center">

<br>

<img src="../docs/logo.png" alt="" width="96">

# Glass Dock

A glass dock for Windows.

<a href="https://github.com/Nixouuu/glass-dock/releases/latest/download/Glass-Dock-Setup.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="../docs/2.1-bouton-telecharger-en-sombre.svg"><img src="../docs/2.1-bouton-telecharger-en-clair.svg" alt="Download for Windows"></picture></a>

<sub>Free · Windows 10 and 11 · No account · One-click updates</sub>

<br>

<a href="https://github.com/Nixouuu/glass-dock/releases/download/linux-v0.1.0-beta/glass-dock-linux-0.1.0-x86_64.tar.gz"><picture><source media="(prefers-color-scheme: dark)" srcset="../docs/linux-bouton-en-sombre.svg"><img src="../docs/linux-bouton-en-clair.svg" alt="Download for Linux (beta)"></picture></a>

<sub>Beta · 64-bit PC · Tried on Fedora KDE</sub>

<br>

<a href="https://discord.gg/ZyQV9QTNZ7"><img src="../docs/2.1-bouton-discord-en.svg" alt="Join the Discord"></a>

<details>
<summary><sub>Language: English</sub></summary>
<br>
<sub><a href="../README.md">Français</a> · English · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (BR)</a> · <a href="README.pt-PT.md">Português (PT)</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a> · <a href="README.he.md">עברית</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pl.md">Polski</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.ar.md">العربية</a> · <a href="README.fa.md">فارسی</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.tr.md">Türkçe</a></sub>
</details>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="../docs/2.1-hero-sombre.webp"><img src="../docs/2.1-hero-clair.webp" alt="Glass Dock: The dock and the control center" width="100%"></picture>

### The dock and the control center

Your pinned and open apps, with magnification and real liquid glass. On one screen, or on all of them. Above it, the control center: Wi-Fi, Bluetooth, sound, brightness. You pick its buttons.

<br><br>

<picture><source media="(prefers-color-scheme: dark)" srcset="../docs/2.1-menus-sombre.webp"><img src="../docs/2.1-menus-clair.webp" alt="Glass Dock: Apps, calendar and notifications" width="100%"></picture>

### Apps, calendar and notifications

The Windows key shows the dock, except in a fullscreen game. Type a name and the apps menu finds it. Your apps are sorted into folders, with the most used first.

Alt+Space opens quick search. If you want, notifications and Alt+Tab turn to glass too, instead of the Windows ones.

<br><br>

<picture><source media="(prefers-color-scheme: dark)" srcset="../docs/2.1-dynamic-glass-sombre.webp"><img src="../docs/2.1-dynamic-glass-clair.webp" alt="Glass Dock: Dynamic Glass" width="100%"></picture>

### Dynamic Glass

Your music, Discord calls, a timer, your files and copied items, at the top of the screen.

<br><br>

<picture><source media="(prefers-color-scheme: dark)" srcset="../docs/2.1-mondes-sombre.webp"><img src="../docs/2.1-mondes-clair.webp" alt="Glass Dock: Animated wallpapers" width="100%"></picture>

### Animated wallpapers

Dunes is free for everyone. Ember, Frost and Neon, then three new wallpapers every month, are in the Glass Club: optional, CA$6.99 per month, on Patreon.

**The Studio**<br>
Color, glass, size: you see every setting live. On first launch, a welcome screen sets up the dock with you, step by step.

</div>

<br>

## Install

<a href="https://github.com/Nixouuu/glass-dock/releases/latest/download/Glass-Dock-Setup.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="../docs/2.1-bouton-telecharger-en-sombre.svg"><img src="../docs/2.1-bouton-telecharger-en-clair.svg" alt="Download for Windows"></picture></a>

1. [Download Glass Dock](https://github.com/Nixouuu/glass-dock/releases/latest/download/Glass-Dock-Setup.exe).
2. Open the file and follow the welcome screen.
3. That's it: the dock tells you when a new version is out.

> Windows may show "Windows protected your PC": this is normal for an independent app whose signature Windows doesn't know yet. Click **More info**, then **Run anyway**. The VirusTotal scans and the file's hash are in [SECURITY.md](../SECURITY.md).

> **Good to know.** Glass Dock by Nixouuu is free and only available here on GitHub. "GlassDock by MaMITs", on the Microsoft Store, is a different app by another team: the two are not connected.

## Linux (beta)

<img src="../docs/linux-centre-en.webp" alt="Glass Dock on Fedora KDE" width="100%">

The same dock, on Linux. This is a first test version: expect some bugs.

1. [Download the Linux beta](https://github.com/Nixouuu/glass-dock/releases/download/linux-v0.1.0-beta/glass-dock-linux-0.1.0-x86_64.tar.gz) (64-bit PC, 16 MB).
2. Extract the folder, then double-click `glass-dock`. If KDE asks a question, choose **Launch**.
3. Nothing happens? Open a terminal in the folder and type `sh installer.sh`.

No password needed. To uninstall: app menu, right-click Glass Dock, **Uninstall**. There are no automatic updates yet: come back here for the new version, your settings are kept.

| Desktop | Status |
|---|---|
| KDE Plasma (Wayland) | Tried on Fedora 45, in a virtual machine. Blur needs KWin 6.7. |
| Hyprland, Sway, niri, Cinnamon, XFCE, MATE, COSMIC | Not tried yet. |
| GNOME (Ubuntu), X11 | Not supported for now. |

**Not tried on a real PC yet:** Wi-Fi, Bluetooth, battery, several screens. **Not ready on Linux yet:** the Glass Club, phone calls and messages.

Something wrong? Tell us on [Discord](https://discord.gg/ZyQV9QTNZ7), with the name of your Linux and desktop.

## Questions

<details>
<summary><b>Does it touch my data?</b></summary>
<br>
No account, no ads, and your files stay on your PC. The dock checks for updates on this page and sends an anonymous counter (how many PCs use it). For lyrics and music videos, it sends the song's title and artist (you can turn them off). For the weather, it sends your location rounded to about 1 km, unless Windows location is off. Everything is explained in <a href="../SECURITY.md">SECURITY.md</a>.
</details>

<details>
<summary><b>How do I go back to the Windows taskbar?</b></summary>
<br>
Windows Settings → Apps → <b>Glass Dock</b> → Uninstall. The taskbar comes back as it was.
</details>

<details>
<summary><b>Does it work with my AirPods?</b></summary>
<br>
Yes: connect in one click. With <a href="https://apps.microsoft.com/search?query=magicpods">MagicPods</a>, you also see the battery of each earbud and the case, in Dynamic Glass.
</details>

<details>
<summary><b>I use SteelSeries Sonar, does it work?</b></summary>
<br>
Yes: the volume and the Game, Chat, Media, Aux and Mic mix are in the control center. Without Sonar, it uses the Windows volume.
</details>

<details>
<summary><b>What about background apps?</b></summary>
<br>
Turn on "Background apps" in the Studio, on the Dock page: they are behind the dock's arrow. Right-click opens the app's real menu, and Shift + right-click opens the dock's. Apps running as administrator, and a few others that Windows protects, keep the dock's menu. If it shows an "App menu" line, that opens theirs.
</details>

<details>
<summary><b>Is it really free?</b></summary>
<br>
Yes, and it will stay that way. Three more animated wallpapers, then three new ones every month, are for the Glass Club, which is optional, at CA$6.99 per month, on Patreon. If you like Glass Dock, you can <a href="https://ko-fi.com/glassdock">buy me a coffee on Ko-fi</a>.
</details>

<br>

<div align="center">

A question, an idea, a bug? Come to the Discord.

<a href="https://discord.gg/ZyQV9QTNZ7"><img src="../docs/2.1-bouton-discord-en.svg" alt="Join the Discord"></a>

[![Version](https://img.shields.io/github/v/release/Nixouuu/glass-dock?style=flat-square&label=version&color=333333&labelColor=111111)](https://github.com/Nixouuu/glass-dock/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Nixouuu/glass-dock/total?style=flat-square&label=downloads&color=333333&labelColor=111111)](https://github.com/Nixouuu/glass-dock/releases)

<sub>Made by <b>nixouuu</b> · <a href="https://github.com/Nixouuu/glass-dock/releases">What's new</a> · <a href="../SECURITY.md">Security</a> · <a href="https://ko-fi.com/glassdock">Support</a></sub>
</div>
