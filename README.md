# Listen Differently
**Free mix-monitoring plugin by SpotLight Software**

![Listen Differently](<Listen Differently.png>)

Listen Differently goes on your master channel and helps you check and compare your mix faster and more easily while you mix. It doesn't change the mix itself – only the way you listen to it.

---

## What's new in v1.0.1

- **Built-in update (SLS Updater)** – in the About window, click **Check for update**. If a new version is available, click it and the built-in SLS Updater downloads the new version from GitHub, checks it, and replaces the old plugin in the same folder. Close your DAW when the updater asks you to.

---

## Features

- **Reference comparison** – quick A/B switching between your mix and a reference track, or both at once (**Hear All**), with level matching
- **Translation check** – how your mix sounds in **mono** and on **small speakers** (phone, laptop)
- **Bass check** – your mix without the bass (**No Bass**), or the bass only (**Just Bass**)
- **Mix Check** – how your mix sounds louder or quieter through a limiter, as it would at master level
- **Sample preview** – samples from your DAW's browser at a safe volume, without affecting your mix
- **Key detect** – shows the key / note of what you hear
- **Protection** – **Mute**, **Bypass** and the safety limiters protect your ears and speakers from sources that are too loud
- **Mini / Bigi** – switch between a small and a big plugin window
- **Custom look** – colours and background pictures, with colour favourites
- **Export / Import** of your settings
- Remembers the window size
- Middle-click any control to reset it to its default value
- **Built-in update** (About → Check for update)

<!-- Add or remove features here so they match the current version -->

---

## Download

👉 **[Download the latest version](../../releases/latest)**

1. Open the **Releases** page and download `ListenDifferently.zip`.
2. Unzip the file.

The zip contains:
- `Listen Differently.vst3` – the plugin
- `Open SLS Plugins Folder` – shortcut to `Documents\SpotLight Software\Plugins`
- `Open SLS Common VST3 Folder` – shortcut to `C:\Program Files\Common Files\VST3\SpotLight Software`
- `README.txt` – this information
- `EULA.txt` – license terms

**Download Listen Differently only from the official GitHub page:**
https://github.com/spotlight-software/Listen-Differently/releases
Copies from other websites may be changed or unsafe.

---

## Installation (Windows)

1. Copy `Listen Differently.vst3` to a folder of your choice.
   The plugin can live in any folder. SpotLight Software recommends:
   ```
   Documents\SpotLight Software\Plugins
   ```
   or the standard VST3 folder, which DAWs scan automatically:
   ```
   C:\Program Files\Common Files\VST3\SpotLight Software
   ```
2. If the plugin is not in the standard VST3 folder, add your folder to the list of VST3 folders your DAW scans (usually in the DAW's plugin settings).
   - *Example, FL Studio:* Options → Manage plugins → Plugin search paths → add the folder
3. Rescan your plugins in your DAW.
   - *Example, FL Studio:* Options → Manage plugins → Find installed plugins
4. Put **Listen Differently** on the **master channel**, last in the chain.

### Shortcuts to the plugin folders

The zip includes two shortcuts that take you straight to the right folder. If the folder does not exist yet, the shortcut creates it first and then opens it.

| Shortcut | Opens |
|---|---|
| **Open SLS Plugins Folder** | `Documents\SpotLight Software\Plugins` |
| **Open SLS Common VST3 Folder** | `C:\Program Files\Common Files\VST3\SpotLight Software` |

- ⚠️ **The shortcuts only open the folder. They do not copy the plugin.** Copy `Listen Differently.vst3` into the opened folder yourself.
- **Open SLS Plugins Folder** always finds your Documents folder, even if you moved it to another drive.
- **Open SLS Common VST3 Folder** needs administrator rights, because it creates a folder inside Program Files. Windows will ask for permission. Click **Yes**.

### Reference track and samples

Listen Differently has three stereo inputs: **Mix** (main input), **Reference** and **Samples**.

1. Load your reference track and your sample preview on separate mixer channels.
2. Send each of them to the master channel as a **sidechain**, not as a normal route. If you use a normal route, all three sum into the main input, and you hear (and render) distortion.
   - *Example, FL Studio:* right-click the route arrow → **Sidechain to this track only** (not "Route to this track only"), then in FL Studio's plugin window, under **Processing → Connections**, set the Reference channel to input 2 and the Samples channel to input 3.
3. In the plugin, switch between **Mix**, **Reference** and **Hear All**.

**Before you export your song, turn on Bypass** (or remove the plugin from the master), so the monitoring settings don't end up in your render.

---

## Requirements

- Windows 10 / 11 (64-bit)
- Any DAW that supports VST3 plugins with sidechain inputs (tested in FL Studio)

---

## Files and folders

Listen Differently saves everything in your Documents folder:
```
Documents\SpotLight Software\
```
- `Settings\listendifferently.sett` – settings for this plugin
- `Settings\yourglobal.sett` – shared settings for all SpotLight Software programs and plugins (colour favourites)
- `Data\Listen Differently\` – exported settings and other data

New versions read your settings from there, so you keep them after updating.

---

## Privacy

Listen Differently **does not collect or send any personal data**.

- No tracking, no analytics, no ads.
- No registration, account or email address needed.
- No strings attached. You don't have to follow any social media accounts or sign up for anything to download and use the plugin. Free means free!
- All settings are stored only on your computer.
- The plugin connects to the internet only when you click:
  - **Check for update** (in the About window): it connects to GitHub only to read the latest version number. No data about you or your computer is sent.
  - **Update**: the built-in SLS Updater downloads the new version from GitHub, checks it, and replaces the old version in the same folder.
  - **links in the About window** (GitHub, Issues, Donate): they open in your web browser.

When you visit GitHub or PayPal, their own privacy policies apply.

---

## Bugs and ideas

Found a bug or have an idea? Open an **[Issue](../../issues)**.
Please include your Windows version, your DAW and its version, and the steps that cause the problem.

---

## Support the project

Listen Differently is free. It is developed by one person in their free time. If the plugin helps your mixes, every donation, big or small, means a lot. It helps me spend more time on new features, bug fixes and new plugins.

☕ **[Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=JTPM49ZXZCQNG)**

Thank you to everyone who supports the project! ❤️

---

## License

Listen Differently is **freeware**: free to use and free to share (original, unmodified, with the EULA). You may **not** sell, modify or repack it. See [EULA.md](EULA.md) for the full terms.

VST is a registered trademark of Steinberg Media Technologies GmbH.

© 2026 SpotLight Software. All rights reserved.
