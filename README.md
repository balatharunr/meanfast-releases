<div align="center">

<img src="assets/logo.png" width="88" alt="MeanFast logo" />

# MeanFast

**Select a word. Press a hotkey. Get the meaning.**<br />
An instant, offline dictionary popup for Windows that opens right next to the word you are reading.

[![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-ba1510?logo=windows&logoColor=white)](#install)
[![Works offline](https://img.shields.io/badge/works-offline-1f1a14)](#privacy)
[![No account](https://img.shields.io/badge/no-account-5a5143)](#privacy)

[![Latest release](https://img.shields.io/github/v/release/balatharunr/meanfast-releases?label=version&color=ba1510)](https://github.com/balatharunr/meanfast-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/balatharunr/meanfast-releases/total?color=1f1a14)](https://github.com/balatharunr/meanfast-releases/releases)



**[Website](https://meanfast.in)** · **[Try the live demo](https://meanfast.in/#try)** · **[Pricing](https://meanfast.in/#buy)** · **[Download](https://github.com/balatharunr/meanfast-releases/releases/latest)** · **[Support](https://meanfast.in/support)**





<img src="assets/hero.gif" width="760" alt="A word is selected in an article, the hotkey is pressed, and the MeanFast popup opens next to it with the meaning, synonyms and examples." />

</div>

## What it does

You hit a word you only half know. Instead of opening a tab, searching, and losing your place:

| 1. Select | 2. Press | 3. Read |
|:---:|:---:|:---:|
| Select the word (or a whole sentence) in the app you are reading. | Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>D</kbd> (you can change it). | A small popup opens beside the word, with an arrow pointing at it. |

It works in most apps where you can select text. A few (some games, windows running as administrator, remote-desktop windows) do not allow it.

## Screenshots

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/word-dark.png" /><img src="assets/word-light.png" alt="The word view: meaning by part of speech, synonyms, examples." /></picture><br /><sub><b>Meanings, synonyms, examples, pronunciation</b></sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sentence-dark.png" /><img src="assets/sentence-light.png" alt="Sentence view: the hard words in a sentence, each with a short meaning." /></picture><br /><sub><b>Select a sentence: it picks out the hard words</b></sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/history-dark.png" /><img src="assets/history-light.png" alt="History view with search and stars." /></picture><br /><sub><b>History on your PC, searchable, with stars</b></sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/settings-dark.png" /><img src="assets/settings-light.png" alt="Settings: show, hide and reorder the sections." /></picture><br /><sub><b>Show, hide and reorder the sections</b></sub></td>
</tr>
</table>

## Features

- **Meanings** grouped by part of speech, with **synonyms**, **antonyms**, **example sentences** and **pronunciation** (IPA and a speaker button).
- **Sentence mode:** select a sentence and MeanFast lists the hard words in it; tap one to look it up.
- **A search box** for words you type, with suggestions and "did you mean".
- **History** that stays on your PC: searchable, with stars. Turn it off any time.
- **Make it yours:** choose which sections show and in what order, text size, light or dark (follows Windows).
- **Fast and small:** about a 12 MB installer; a hotkey press opens the popup without leaving your app.
- **Updates itself** from inside the app.

- Try the real interface in your browser, no install: **[live demo](https://meanfast.in/#try)**.


## Privacy

- The dictionary is **bundled in the app and works offline**. The text you select is looked up on your PC and **never sent anywhere**.
- **No account, no analytics, no telemetry.** History and settings are stored locally.
- The app goes online only to **check your license** (it sends the license key and your PC's name to the payment provider's license service) and to **check for updates** (a small file from GitHub). The "Search Google" and "Translate" buttons open your browser, only when you click them.
- MeanFast briefly copies your selection through the clipboard to read it, then puts your previous clipboard back.

## Pricing and license

One-time purchase, **no subscription**. **$12**, or **$6 (50% off) for the first 20 buyers**, plus tax where it applies.
One license key works on up to **3 PCs** at once and includes **all updates of version 1.x**.
Try the real interface first in the **live demo**; purchases are final once a key is issued, apart from the cases in the refund policy.

**[Buy MeanFast](https://meanfast.in/#buy)**


## Install

1. Buy a license: you receive a key by email and on the thank-you page.
2. Download `meanfast-setup.exe` from the **[latest release](https://github.com/balatharunr/meanfast-releases/releases/latest)** (Windows 10 or 11, 64-bit). It installs for your user account, no administrator rights needed.
3. Windows may say **"unknown publisher"**: MeanFast is a new app and does not have a paid code-signing certificate yet. Click **More info**, then **Run anyway**. You can compare the file's SHA-256 with the one in the release notes.
4. Open MeanFast. The first time it asks for your key: paste it and press **Activate**. Closing the window keeps it running in the tray. Select a word anywhere and press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>D</kbd>.

The installer is the same for everybody and does nothing without a license key. To move a license to a new PC, deactivate it on the old one first (Settings, then License).

## FAQ

**Which apps does it work in?** Most apps where you can select text. Windows running as administrator, some games and remote-desktop windows block it.<br />
**Does it need internet?** Only for license checks and updates. Looking things up is fully offline.<br />
**Mac?** Not yet. If you want it, say so in [an issue](https://github.com/balatharunr/meanfast-releases/issues/new/choose).<br />
**Something is broken.** [Open an issue](https://github.com/balatharunr/meanfast-releases/issues/new/choose) with your Windows version and the steps to reproduce it.

## Roadmap

macOS version · a code-signed installer (removes the "unknown publisher" warning) · more dictionary languages.

## Support

[Open an issue](https://github.com/balatharunr/meanfast-releases/issues/new/choose)
, or write to support@meanfast.in.
Security problems: see [SECURITY.md](SECURITY.md).

## Credits

Dictionary data: [Open English WordNet 2025](https://en-word.net) (CC BY 4.0), derived from Princeton WordNet 3.1. Pronunciations: [CMU Pronouncing Dictionary](https://github.com/cmusphinx/cmudict). Spelling suggestions use the [SymSpell](https://github.com/wolfgarbe/SymSpell) frequency list (MIT). Built with [Tauri](https://tauri.app). The full third-party notices are shown inside the app (Settings, then About).

## License

MeanFast is proprietary software, © its author. This repository holds the **releases and the issue tracker** only; see [LICENSE.md](LICENSE.md).
