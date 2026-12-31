# Spectrum for PhoneBox

[Russian guide](README.ru.md) · [Download](https://github.com/ArkTarusov/phonebox-spectrum/releases/latest)

An unofficial standalone music visualizer for [PhoneBox](https://github.com/ersinkoc/phonebox). Put a 4×2 tile below Now Playing, or give the visualizer a page of its own. Tap to choose from 19 effects. Start with Flow and let each new track bring up the next effect.

| Flow | Tunnel | 3D bars |
| :---: | :---: | :---: |
| ![Flow](previews/flow.webp) | ![Tunnel](previews/tunnel.webp) | ![3D bars](previews/bars.webp) |
| **Plasma** | **Fractal** | **Sparks** |
| ![Plasma](previews/plasma.webp) | ![Fractal](previews/fractal.webp) | ![Sparks](previews/sparks.webp) |

Flow maps the 48 spectrum bands from bass on the left to treble on the right. Meters and decorative effects respond to peaks immediately and fade over about 0.6 seconds from full scale at normal speed. History views keep shorter trails so successive hits stay distinct.

Tunnel, Plasma, Fractal, Orbit, Liquid metal, Lissajous and Starfield move as the spectrum changes. Once the levels settle, the picture holds still. A timer can still switch effects while sound is playing.

## New in v0.2.0

| Liquid metal | Lissajous |
| :---: | :---: |
| ![Shifting metallic reflections](previews/metal.webp) | ![Lissajous curves with glowing trails](previews/lissajous.webp) |
| **Starfield** | **Retro** |
| ![Star streaks in perspective](previews/starfield.webp) | ![Segmented bars with falling peaks and a band trace](previews/retro.webp) |

The previews use simulated spectrum levels. The widget draws the live spectrum supplied by PhoneBox. It needs no extra desktop service, Android app or API key.

**Choose one install method.** Both use the Custom HTML widget in **Settings → Pages**. The source code ZIP on GitHub is a repository snapshot. The PhoneBox Plugins installer cannot install it.

## Install on an existing page

1. Open [Spectrum.html](Spectrum.html) for English or [Spectrum.ru.html](Spectrum.ru.html) for Russian. Copy the entire file using GitHub’s **Copy raw file** button.
2. In **PhoneBox Settings → Pages**, add a **Custom HTML** widget and paste the code into its HTML field. Leave the web address empty.
3. Turn on **Receive the audio spectrum**. A 4×2 tile works well below the player. Save, open the page on your panel and play audio on the computer.

## Install as a separate page

Download **PhoneBox-Spectrum.json** (English) or **PhoneBox-Spectrum.ru.json** (Russian) from the [latest release](https://github.com/ArkTarusov/phonebox-spectrum/releases/latest). Each file contains one page with one 12×6 widget. Import just one file in **Settings → Pages → Import**.

> [!IMPORTANT]
> Review the HTML first. In PhoneBox 0.13.9 and 0.13.10, choose **OK** on the first prompt to keep the Custom HTML if you trust it. On the second prompt asking whether to replace all pages, choose **Cancel** to append the new page. **OK on that second prompt replaces your existing pages.** Check the page list before saving.

## Update or remove

To update the widget in place, replace its HTML and save. Importing the page again can create a duplicate.

To stop spectrum delivery to the tile, turn off **Receive the audio spectrum** and save. To uninstall, delete just the Spectrum tile. If you imported a dedicated page and have not added anything else to it, you can remove that page instead. Save the change.

## Controls

![Effect picker](previews/menu.png)

Tap the visualization to pick an effect. **Covers** opens three built-in illustrations. **Auto** switches between manual selection, track changes, and intervals of 30 seconds, 1 minute or 3 minutes. Timers advance only on non-silent frames with the menu closed.

By default, the widget starts in **Flow** with **By track** enabled. Track changes use the title and artist supplied by PhoneBox. If a player provides no title, use a timer. In silence, peaks fall, particles fade and history scrolls out before drawing stops. If you see **No spectrum data**, check the spectrum option and the panel’s connection to the computer.

### Customize the visualizer

![Live palette editor](previews/style.png)

Open **Auto** from the effect picker.

- **Favorites** limits automatic rotation to the highlighted effects. Tap the count to finish. Clear all highlights to rotate through all 19. Manual selection always shows every effect.
- **Style** previews six palettes, extra glow, gain and animation speed. Gain changes the response to sound. Speed changes motion and decay while the rotation timer keeps real time. Tap ↺ to reset the style or ✓ to return to the visualizer. The original palette with zero extra glow avoids extra filter passes.
- **Presets** has three slots. Save the current effect, cover, style, favorites and rotation schedule together. Tap a saved effect to recall it. Changes made on the panel last until PhoneBox reloads the widget.

### Keep settings across reloads

Download [Spectrum.html](Spectrum.html) as a raw file and open it locally in a desktop browser. This preview uses simulated levels and plays no audio. Configure the widget, then choose **Auto → Presets → Download HTML**. The file includes the current setup and all three slots. Paste the contents of **Spectrum.custom.html** into the existing Custom HTML tile and save in PhoneBox. To change the defaults later, open the customized file in your browser again.

## What the widget reads, stores and sends

PhoneBox runs this widget in a sandboxed Custom HTML frame. The widget reads connection status, 48 spectrum levels and the current media title, artist and playback flag. It keeps a short visual history and selections in memory. PhoneBox saves the widget code and layout with your other settings. The visualizer makes no network requests, records no audio, runs no shortcuts and uses no browser storage. Only the standalone local preview offers a file download.

## Compatibility

Tested on Windows 10 Pro with Chromium and PhoneBox’s 0.13.10 web demo for both languages, including page import, all 19 effects, rotation, silence and reconnection. Page import also passed on the 0.13.9 demo. These checks use simulated data. Performance varies by device and effect.

## Feedback

[Open an issue](https://github.com/ArkTarusov/phonebox-spectrum/issues) with the PhoneBox version, device, browser or Android System WebView version, effect and steps to reproduce. Please leave out your PhoneBox configuration and personal media details.

[PhoneBox Custom HTML guide](https://github.com/ersinkoc/phonebox/blob/main/docs/GUIDE.md#widgets)

## Share your own effect

Have a favorite visualization from an old music player, or an idea of your own? [Suggest an effect](https://github.com/ArkTarusov/phonebox-spectrum/issues/new) or send a pull request. A short preview helps people see how it moves.

For a new effect, update both HTML files and the matching JSON pages. Check the effect on a 4×2 tile, including what happens when the sound stops. Keep the widget self-contained and use original artwork.

## License

[MIT](LICENSE) © 2026 ArkTarusov.
