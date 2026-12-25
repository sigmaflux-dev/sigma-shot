<p align="right"><b>English</b> · <a href="README.md">Русский</a></p>

<p align="center"><img src="icon.png" width="88" height="88" alt="Sigma-Shot icon"></p>

<h1 align="center">Sigma-Shot</h1>

<p align="center"><strong>Free screenshot tool and editor for Windows and macOS.</strong><br>
Select a region, the whole screen or a long scrolling page, add arrows, text and a marker — then copy or save PNG in seconds.<br>
No account and no cloud: captures stay on your computer.</p>

<h2 align="center">Download</h2>

<div align="center">
<table>
  <tr>
    <td align="center" width="280">
      <img src="assets/platform-windows.svg" width="48" height="48" alt="Windows"><br><br>
      <strong>Windows 10/11 x64</strong><br>
      <sub>.exe installer · 4.7 MB · v0.3.1</sub><br><br>
      <a href="https://github.com/sigmaflux-dev/sigma-shot/releases/download/v0.3.1/SigmaShot-0.3.1-x64-setup.exe"><strong>Download for Windows ↓</strong></a>
    </td>
    <td align="center" width="280">
      <img src="assets/platform-macos.svg" width="48" height="48" alt="macOS"><br><br>
      <strong>macOS 14+ · Apple Silicon</strong><br>
      <sub>.zip archive · 3.8 MB · v0.2.1</sub><br><br>
      <a href="https://github.com/sigmaflux-dev/sigma-shot/releases/download/v0.2.1/SigmaShot-0.2.1-macos-arm64.zip"><strong>Download for macOS ↓</strong></a>
    </td>
  </tr>
</table>
</div>

<p align="center"><sub>The links start the download right away, with no release page in between. On macOS the app is called «Снимок» (Snimok). <a href="https://github.com/sigmaflux-dev/sigma-shot/releases">Other versions →</a></sub></p>

## Why Sigma-Shot

- **Three capture modes** — a region, the whole screen or a full scrolling page (up to 48 screens and 16,000 px high).
- **The editor opens right away** — rectangle, ellipse, line, arrow, pencil, marker, mosaic, text and eyedropper; palette, HEX, undo, dark and light themes.
- **One step to done** — copy or save PNG and the editor closes by itself; the save folder is remembered.
- **Free and local** — no sign-up or subscription; image search in Yandex and Google only runs when you choose it.

## What it looks like

![Sigma-Shot editor over sigmaflux.ru: a 2740×1400 px selection, dimmed background, a marker stroke, an arrow, an outline and toolbars](screenshots/editor.jpg)
<sub>The editor over sigmaflux.ru: a 2740×1400 px selection, dimmed background, frame handles, a marker stroke, an arrow and an outline, the tool palette on the right and actions below.</sub>

![Sigma-Shot editor over mosdisplay.ru: a 2300×1440 px selection, labels, an arrow, a box and the color panel](screenshots/colors.jpg)
<sub>The editor over mosdisplay.ru with the color panel open: quick swatches, stroke width, palette and the HEX field (<code>#007AFF</code>).</sub>

## Sigma-Shot features

**Capture**

- A region (`⌘⇧2` or `Ctrl+Shift+2`), the full screen (`⌘⇧1` or `Ctrl+Shift+1`) or a whole scrolling page (`⌘⇧6` or `Ctrl+Shift+6`).
- Full-page capture scrolls the page: it is made for regular websites — up to 48 screens, 16,000 px high and 150 MB. On endless feeds stitching may stop earlier.

**Editor**

- Opens right after selection. The background is dimmed, the frame resizes by its handles and annotations stay in place.
- Rectangle, ellipse, line, arrow, pencil, marker, mosaic, text and eyedropper. Elements can be moved and resized; `⌘Z` / `Ctrl+Z` undoes.
- Five quick colors (`1`–`5`), a custom palette, a HEX field and the eyedropper.
- Copy (`⌘C` / `Ctrl+C`), save as PNG (`⌘S` / `Ctrl+S`), print (`⌘P` / `Ctrl+P`). After a successful action the editor closes by itself. The save folder can be chosen in settings, and the last folder picked in the save dialog is remembered.
- Dark and light themes.

**Image search**

- Search by image in Yandex and Google. It relies on their services: if they change something, open the search manually instead.

## Keyboard shortcuts

| Action | macOS | Windows |
| --- | --- | --- |
| Capture region / full screen / whole page | `⌘⇧2` / `⌘⇧1` / `⌘⇧6` | `Ctrl+Shift+2` / `Ctrl+Shift+1` / `Ctrl+Shift+6` |
| Copy / save / print | `⌘C` / `⌘S` / `⌘P` | `Ctrl+C` / `Ctrl+S` / `Ctrl+P` |
| Undo | `⌘Z` | `Ctrl+Z` |
| Close the editor | `Esc` or `⌘W` | `Esc` or `Ctrl+W` |
| Selection, rectangle, ellipse | `V`, `R`, `O` | `V`, `R`, `O` |
| Line, arrow, pencil | `L`, `A`, `P` | `L`, `A`, `P` |
| Marker, mosaic, text, eyedropper | `H`, `B`, `T`, `I` | `H`, `B`, `T`, `I` |
| Quick colors | `1`–`5` | `1`–`5` |

Letter keys also work in the Russian keyboard layout. The mouse wheel changes stroke width or text size. While typing text, `Enter` commits it and `Shift+Enter` inserts a line break. Capture shortcuts can be remapped in settings — the gear in the bottom panel.

## Install Sigma-Shot

### Windows 10 1903+ and Windows 11 x64

Requires Windows 10 version 1903 or later, or Windows 11, 64-bit (x64).

1. Download `SigmaShot-0.3.1-x64-setup.exe` (the “Download for Windows” button above starts the download right away) and run it.
2. Installation is per-user into `%LOCALAPPDATA%\Sigma-Shot` and does not require administrator rights. If needed, the installer deploys the WebView2 runtime itself (an internet connection is required for that).
3. Windows may show the blue “Windows protected your PC” dialog: this is the SmartScreen warning for an app without a paid code-signing certificate. Click **More info**, then **Run anyway**.
4. On the last step the installer shows useful links: the Telegram blog “Атлант расправил кошелек — блог Mosdisplay и Sigma Flux” (Atlas Shrugged the Wallet — Mosdisplay & Sigma Flux blog), Telegram, VK, `sigmaflux.ru` and GitHub. Links open in your browser on click.
5. After installation Sigma-Shot lives in the system tray and the Start menu. Capture a region with `Ctrl+Shift+2`, the full screen with `Ctrl+Shift+1`, the whole page with `Ctrl+Shift+6`. Tray menu: capture actions, “Start at login” and “Quit”.

### macOS 14+ (Apple Silicon) — version 0.2.1

A macOS build of 0.3.x has not been published yet; the current Mac version is 0.2.1, where the app is called «Снимок» (Snímok). Requires macOS 14 or later and an Apple Silicon Mac.

1. Download `SigmaShot-0.2.1-macos-arm64.zip` from the [v0.2.1 release page](https://github.com/sigmaflux-dev/sigma-shot/releases/tag/v0.2.1) and unzip it.
2. Drag «Снимок.app» into Applications.
3. Open the app. macOS warns that the developer is not verified: this is normal for a free app with local signing.
4. Allow Screen Recording: System Settings → Privacy & Security → Screen Recording → enable «Снимок». The app may ask to restart afterwards.

After launch the app lives in the menu bar.

#### If Gatekeeper says “Cannot verify the developer” or “App is damaged”

The app is signed without Apple notarization, so macOS blocks it on first launch. Right-click the app → Open → Open. If there is no Open button: System Settings → Privacy & Security → Open Anyway. If the system says the app is damaged, delete «Снимок.app» and unzip the archive again in Finder.

## Privacy

Everything runs on your computer: captures are not sent anywhere until you choose image search yourself. In that case the selected fragment goes to the service you picked — Yandex or Google.

## Known limits

- The source code is not publicly available.
- Windows requires Windows 10 1903+ or Windows 11 x64. The installer is not signed with a paid certificate, so SmartScreen shows “More info → Run anyway”.
- macOS 14 or later is required; only Apple Silicon is supported. There is no Apple notarization: the first launch goes through right-click → Open or Open Anyway.
- Image search depends on Yandex and Google services. If they change something, open the search manually instead.
- Full-page capture is made for regular websites: up to 48 screens, 16,000 px high and 150 MB. On endless feeds stitching may stop earlier.

## Feedback

Found a problem or missing a tool — open an [issue](https://github.com/sigmaflux-dev/sigma-shot/issues). Tell what you did and what you expected to see.

## Developer

Sigma-Shot is developed by Sigma Flux · Daniil Frolov ([@sigmaflux-dev](https://github.com/sigmaflux-dev)) — more projects and contacts in the GitHub profile.
