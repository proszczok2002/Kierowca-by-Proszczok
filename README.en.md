# Kierowca by Proszczok

[Polski](README.md) · [Official website](https://proszczok.pl/kierowca/?lang=en) · [Contact and issues](https://github.com/proszczok2002/Kierowca-by-Proszczok/issues)

An NVDA add-on that routes synthesizer speech or application audio through Virtual Audio Cable to a TeamTalk microphone or another communication app. Start or stop routing with **NVDA+Shift+Alt+K**.

## Download

**Current version: 1.79.** A rapid repeat of the shortcut no longer reverses the last routing toggle.

[Download the latest add-on from proszczok.pl](https://proszczok.pl/kierowca/Kierowca%20by%20Proszczok.nvda-addon)

[Download the 1.79 add-on file directly from GitHub](https://github.com/proszczok2002/Kierowca-by-Proszczok/releases/download/v1.79/Kierowca-by-Proszczok-1.79.nvda-addon)

GitHub provides documentation, release history, contact and an additional manual download of the `.nvda-addon` file. Each release includes its own installer, identical to the package on the author's website. Automatic updates continue to use **proszczok.pl** exclusively.

## Features

- Routes NVDA speech, music and application audio to a communication app's input.
- Saves source and target choices and identifies devices by name.
- Announces start and stop with speech and tones.
- Provides an optional status banner and audio-stream monitoring.
- Remains off after restarting NVDA until manually enabled.
- Requests consent before an update and separately before restarting NVDA.
- Includes a Support menu with PayPal, Revolut and the author's website.

## Requirements and installation

Windows, NVDA 2023.1 or later, installed Virtual Audio Cable, and TeamTalk or another communication app. Typical routing requires two separate virtual cables.

1. Download the `.nvda-addon` file from the official website.
2. Open it, confirm installation and restart NVDA.
3. Open **NVDA → Tools → Kierowca by Proszczok → Ustawienia… (Settings)**.
4. Select the source and target, then press **NVDA+Shift+Alt+K**.

## Example: Line 1 → Line 3 → TeamTalk

1. In NVDA settings, select **Line 1** as the speech output device. To share audio from another app, set its output to **Line 1** in the Windows volume mixer.
2. In Kierowca, select **Line 1** recording as the source and **Line 3** playback as the target.
3. In TeamTalk, select **Line 3** recording as the microphone and use headphones or speakers for playback.

Kierowca's output and TeamTalk's microphone must use **the same cable number**. Kierowca does not change TeamTalk's microphone selection.

## Contact

[Ask a question, report a bug or request a feature](https://github.com/proszczok2002/Kierowca-by-Proszczok/issues/new/choose).

Issues are public. Include the add-on and NVDA versions, your cable setup and steps to reproduce. Remove private information from log excerpts before posting.

[Changelog](CHANGELOG.md) · [Release announcements](https://github.com/proszczok2002/Kierowca-by-Proszczok/releases) · [Privacy policy](https://proszczok.pl/privacy.html)

## Support the author

[PayPal](https://paypal.me/proszczok) · [Revolut](https://revolut.me/r_rosiejka) · [Author website](https://proszczok.pl/)

## Repository contents

The repository files contain documentation, release information and issue forms. Ready-to-install packages are separate GitHub Releases assets. Development sources are maintained separately. The downloadable NVDA package includes modules needed to run the add-on; keeping sources out of the repository files does not conceal the contents of that package.
