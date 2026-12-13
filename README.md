<p align="center"><img src="docs/logo.png" width="140" alt="Vakku logo"></p>

# Vakku · വാക്ക്

**VAAK-ku** means *word* in Malayalam. Vakku is a small, fully offline Android app for learning
**English, Malayalam, Arabic, Hindi and Burmese**: no ads, no account, no internet permission.
It speaks every word with your phone's own text-to-speech voice.

![Vakku screens](docs/preview.jpg)

## What's inside

- **About 307,000 words.** English 104,517 · Malayalam 72,210 · Hindi 59,219 · Arabic 50,963 · Burmese 20,681.
- **Real topics, not number bands.** Every word is sorted into one of about 30 topics:
  Greetings, People & family, Body, Health, Food & drink, Animals, Plants, Nature & weather, Home, Clothes,
  Travel, Places, Things & tools, Technology, Time, Numbers, Colours, Feelings, Work & money, School,
  Language, Society, Sport & music, Materials, Ideas, Events, Moving, Doing & making, Thinking & senses,
  Describing words, How/when/where and Small words. Within a topic, the most common words come first.
- **Easy pronunciations** in English letters for every word (for example `ningalude peru enthaanu?`,
  `kyay-zu tin-ba-de`, `kayf haalak?`).
- **Pronunciation in your own letters.** Pick *Your language* on the first screen, and pronunciations are
  also written in Malayalam, Hindi or Arabic script (for example Arabic كيف حالك → `കയ്ഫ് ഹാലക്`).
- **Translate.** Type in any of the five languages and get it in another, with pronunciation:
  - 201 everyday phrases, written by hand for all five languages, are matched first (even with typos).
  - Anything else is translated word by word from the dictionaries, as a rough guide.
  - It detects the script you type in and switches the *From* language for you.
  - **Show** puts the phrase full screen, so you can show it to someone.
- **English learners** see each English word's meaning in Malayalam, Hindi, Arabic and Burmese.
- **Practice, Letters and Numbers** work the same way as in Padam.
- **Backup.** Export your progress to an XML file and restore it from the ⋮ menu.
- **Design.** Material 3 Expressive, the Android 16/17 look: expressive shapes, springy motion, frosted bars,
  colours taken from each flag, and light and dark mode. The icon is a classic matte design and supports Pixel's themed icons.

## Build the APK with GitHub (no computer setup needed)

1. Create a new GitHub repository (for example `Vakku`) and upload everything in this folder.
   Use **Add file → Upload files** and drag the folders in.
2. Add your signing key in **Settings → Secrets and variables → Actions**. You can reuse the same two
   secrets as Padam:
   - `KEYSTORE_BASE64`
   - `KEYSTORE_PASSWORD`
   The key alias inside the keystore is `sayit`.
3. Open **Actions → Build Vakku APK**. Every push builds a signed APK; download it from the run's
   **Artifacts** (`Vakku-apk`).

App ID: `com.ijaz.vakku`. It installs next to Padam, not over it.

## Voices

Vakku uses the text-to-speech engines installed on your phone. If the default engine has no voice for a
language (Google has no Burmese, for example), Vakku automatically uses another installed engine that has
one, such as eSpeak NG from F-Droid or SM Myanmar TTS.

## Good to know

- Translation is offline, so it can't understand grammar the way an online translator does. Phrases are
  exact; word-by-word results are a guide.
- Topics and meanings were sorted automatically using WordNet and free dictionaries (Wiktionary, Olam, FreeDict,
  an English-Hindi CSV dictionary and others), so a few words may sit in an odd topic or have an imperfect meaning.
- About 35,000 of the Arabic words came without vowel marks. Their vowels were added automatically (Mishkal), so
  their pronunciations are good guesses rather than checked. The common, hand-checked words come first.
- The Arabic phrases are Modern Standard Arabic addressed to a man. The Hindi and Burmese phrases use a male
  speaker's forms.

---
by ijaz | a little love from kerala ❤️🌴
