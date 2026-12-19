<p align="right"><b>English</b> · <a href="README.md">Русский</a></p>

<p align="center"><img src="icon.png" width="88" height="88" alt="Sigma Shot icon"></p>

<h1 align="center">Sigma Shot</h1>

<p align="center"><strong>Screenshotter and editor for macOS and Windows.</strong><br>
Select a region or a whole page — mark it up, copy or save.<br>
The editor opens right after selection; captures stay on your computer unless you choose image search yourself.</p>

<p align="center"><a href="https://github.com/sigmaflux-dev/sigma-shot/releases/latest"><img src="assets/download-button-en.svg" width="272" height="56" alt="Download Sigma Shot for macOS"></a></p>

<p align="center"><sub>v0.3.0 · macOS 14+ (Apple Silicon) · Windows 10 1903+/11 x64</sub></p>

The app is called «Снимок» (Snímok) on your Mac. A small tool I built for myself and decided to release.

## At a glance

- **Editor right away** — selection opens a frame on a dimmed background: draw, annotate, hide what you do not need.
- **Three ways to capture** — a region, the whole screen or a full scrolling page.
- **Local by default** — captures stay on your computer; nothing leaves it unless you send it to image search yourself.

## What it looks like

![Sigma Shot editor over sigmaflux.ru: a 2740×1400 px selection, dimmed background, a marker stroke, an arrow, an outline and toolbars](screenshots/editor.jpg)
<sub>The editor over sigmaflux.ru: a 2740×1400 px selection, dimmed background, frame handles, a marker stroke, an arrow and an outline, the tool palette on the right and actions below.</sub>

![Sigma Shot editor over mosdisplay.ru: a 2300×1440 px selection, labels, an arrow, a box and the color panel](screenshots/colors.jpg)
<sub>The editor over mosdisplay.ru with the color panel open: quick swatches, stroke width, palette and the HEX field (<code>#007AFF</code>).</sub>

## Features

**Capture**

- A region (`⌘⇧2`), the full screen (`⌘⇧1`) or a whole scrolling page (`⌘⇧6`).
- Full-page capture scrolls the page: it is made for regular websites — up to 48 screens, 16,000 px high and 150 MB. On endless feeds stitching may stop earlier.

**Editor**

- Opens right after selection. The background is dimmed, the frame resizes by its handles and annotations stay in place.
- Rectangle, ellipse, line, arrow, pencil, marker, mosaic, text and eyedropper. Elements can be moved and resized; `⌘Z` undoes.
- Five quick colors (`1`–`5`), a custom palette, a HEX field and the eyedropper.
- Copy (`⌘C`), save as PNG (`⌘S`), print (`⌘P`).
- Dark and light themes.

**Image search**

- Search by image in Yandex and Google. It relies on their services: if they change something, open the search manually instead.

## Keyboard shortcuts

| Action | Keys |
| --- | --- |
| Capture region / full screen / whole page | `⌘⇧2` / `⌘⇧1` / `⌘⇧6` |
| Copy / save / print | `⌘C` / `⌘S` / `⌘P` |
| Undo | `⌘Z` |
| Close the editor | `Esc` or `⌘W` |
| Selection, rectangle, ellipse | `V`, `R`, `O` |
| Line, arrow, pencil | `L`, `A`, `P` |
| Marker, mosaic, text, eyedropper | `H`, `B`, `T`, `I` |
| Quick colors | `1`–`5` |

Letter keys also work in the Russian keyboard layout. The mouse wheel changes stroke width or text size. While typing text, `Enter` commits it and `Shift+Enter` inserts a line break. Capture shortcuts can be remapped in settings — the gear in the bottom panel.

On Windows the same actions use `Ctrl` instead of `⌘`: capture region / screen / page — `Ctrl+Shift+2` / `Ctrl+Shift+1` / `Ctrl+Shift+6`, copy / save / print — `Ctrl+C` / `Ctrl+S` / `Ctrl+P`, undo — `Ctrl+Z`, close — `Esc` or `Ctrl+W`. Capture shortcuts can be remapped in settings.

## Install

Requires macOS 14 or later and an Apple Silicon Mac.

1. Download `SigmaShot-0.3.0-macos-arm64.zip` from the [releases page](https://github.com/sigmaflux-dev/sigma-shot/releases/latest) and unzip it.
2. Drag «Снимок.app» into Applications.
3. Open the app for the first time — see below.

## First launch and permissions

The app is signed without Apple notarization, so macOS blocks it on first launch.

- Right-click the app → Open → Open.
- If there is no Open button: System Settings → Privacy & Security → Open Anyway.
- Allow Screen Recording: System Settings → Privacy & Security → Screen Recording → enable «Снимок».

After launch the app lives in the menu bar.

## Windows 10 1903+ and Windows 11 x64

Requires Windows 10 version 1903 or later, or Windows 11, 64-bit (x64).

1. Download `SigmaShot-0.3.0-x64-setup.exe` from the [releases page](https://github.com/sigmaflux-dev/sigma-shot/releases/latest) and run it.
2. Installation is per-user and does not require administrator rights. If needed, the installer deploys the WebView2 runtime itself (an internet connection is required for that).
3. Windows may show the blue “Windows protected your PC” dialog: this is the SmartScreen warning for an app without a paid code-signing certificate. Click **More info**, then **Run anyway**.
4. After installation, Sigma Shot lives in the system tray and the Start menu. Capture a region with `Ctrl+Shift+2`, the full screen with `Ctrl+Shift+1`, the whole page with `Ctrl+Shift+6`. Tray menu: capture actions, “Start at login” and “Quit”.

## Privacy

Everything runs on your computer: captures are not sent anywhere until you choose image search yourself. In that case the selected fragment goes to the service you picked — Yandex or Google.

## Known limits

- The source code is not publicly available.
- macOS 14 or later is required; only Apple Silicon is supported. The app will not run on Intel Macs.
- Windows requires Windows 10 1903+ or Windows 11 x64. The installer is not signed with a paid certificate, so SmartScreen shows “More info → Run anyway”.
- There is no Apple notarization: the first launch goes through right-click → Open or Open Anyway.
- Image search depends on Yandex and Google services. If they change something, open the search manually instead.
- Full-page capture is made for regular websites: up to 48 screens, 16,000 px high and 150 MB. On endless feeds stitching may stop earlier.

## Feedback

Found a problem or missing a tool — open an [issue](https://github.com/sigmaflux-dev/sigma-shot/issues). Tell what you did and what you expected to see.

## Developer

Sigma Shot is developed by Sigma Flux · Daniil Frolov ([@sigmaflux-dev](https://github.com/sigmaflux-dev)) — more projects and contacts in the GitHub profile.
