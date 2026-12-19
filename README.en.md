<p align="right"><b>English</b> · <a href="README.md">Русский</a></p>

<table>
  <tr>
    <td width="116" valign="top"><img src="icon.png" width="104" height="104" alt="Sigma Shot icon"></td>
    <td valign="top">
      <h1>Sigma Shot</h1>
      <p><strong>Screenshotter and editor for macOS: select a region or a whole page, mark it up, copy or save.</strong> The editor opens right after selection, and captures stay on your Mac unless you choose image search yourself.</p>
      <p><a href="https://github.com/sigmaflux-dev/sigma-shot/releases/latest"><img src="assets/download-button-en.svg" width="272" height="56" alt="Download Sigma Shot for macOS"></a><br>
      <sub>v0.1.0 · macOS 14+ · Apple Silicon</sub></p>
    </td>
  </tr>
</table>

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

## Install

Requires macOS 14 or later and an Apple Silicon Mac.

1. Download `SigmaShot-0.1.0-macos-arm64.zip` from the [releases page](https://github.com/sigmaflux-dev/sigma-shot/releases/latest) and unzip it.
2. Drag «Снимок.app» into Applications.
3. Open the app for the first time — see below.

## First launch and permissions

The app is signed without Apple notarization, so macOS blocks it on first launch.

- Right-click the app → Open → Open.
- If there is no Open button: System Settings → Privacy & Security → Open Anyway.
- Allow Screen Recording: System Settings → Privacy & Security → Screen Recording → enable «Снимок».

After launch the app lives in the menu bar.

## Privacy

Everything runs on your computer: captures are not sent anywhere until you choose image search yourself. In that case the selected fragment goes to the service you picked — Yandex or Google.

## Known limits

- The source code is not publicly available.
- macOS 14 or later is required; only Apple Silicon is supported. The app will not run on Intel Macs.
- There is no Apple notarization: the first launch goes through right-click → Open or Open Anyway.
- Image search depends on Yandex and Google services. If they change something, open the search manually instead.
- Full-page capture is made for regular websites: up to 48 screens, 16,000 px high and 150 MB. On endless feeds stitching may stop earlier.

## Feedback

Found a problem or missing a tool — open an [issue](https://github.com/sigmaflux-dev/sigma-shot/issues). Tell what you did and what you expected to see.

## Developer

Sigma Shot is developed by Sigma Flux · Daniil Frolov ([@sigmaflux-dev](https://github.com/sigmaflux-dev)) — more projects and contacts in the GitHub profile.
