<div align="center">

<img src="images/bridge-h.svg" width="88" height="88" alt="Humanara Bridge H logo">

# Humanara

**Understand. Assist. Connect.**

A companion you can talk to, powered by OpenAI.

[Humanara website](https://humanara.web.app/)

</div>

## Start with a conversation

Some ideas are easier to talk through than to type out. Use Humanara to practice for a presentation, plan a lesson, or think through a project. Start with your own words; you don’t need to learn any commands. We call the companion **Patriot** in our story. When you set up Humanara, you choose a name of your own.

## One spoken task, one completed change

In a private PC pilot, Rajiv spoke directly to America and asked it to pick a
small Jira task. He did not need a terminal, a typed prompt, or agents to
manage. They could keep talking while America coordinated two independent
reviews, ran checks in Google Cloud, and carried the change through a reviewed
merge. Jira recorded the result. Codex and the development tools worked behind
the scenes.

Rajiv tested both voice routes. In the direct API voice setup he tried, some
replies dropped words or stopped early, and that route was set up for
conversation only. With ChatGPT conversation paired with Codex, he found it
faster and easier to get work done, and the conversation picked up his context
more naturally. This describes the Humanara setups he tried.

In a separate Android test, America spoke a build request aloud to Nova, the
named Humanara Companion on our test phone. Nova started the Google Cloud job.
We also verified a signed ARM64 update and checked a small change on the phone
in related pilot runs. Rajiv separately observed Nova start a cloud build,
retrieve the APK, and install it after disconnecting from the PC. These
were private tests, not an Android download.

[Read the pilot story on Humanara](https://humanara.web.app/#voice-to-delivery).
The engineering workflow is not a feature of the downloads below.

## Downloads

**[Download Humanara for Windows (x64) — Preview 7](https://github.com/rajiv-sit/humanara-downloads/releases/download/v0.1.0-preview.7/Humanara-Windows.exe)** · [Release notes and checksum](https://github.com/rajiv-sit/humanara-downloads/releases/tag/v0.1.0-preview.7)

**Windows SHA-256:** `6509a5e6e754e65748010920b89d46e1fc83e4164c6164f0f846f32df2c02b5e`

**Updating to Preview 7?** Run the new installer once. After that, open **Humanara** on your desktop, or **Humanara Windows** if you already had a Humanara shortcut. Setup leaves existing shortcuts in place. If both names are taken, use the path Setup shows for reopening the preview.

### What's new in Preview 7

- Choose a **Male** or **Female** companion mascot. This changes the on-screen portrait, not the companion's voice or name.
- The **Conversation** view has updated controls for starting and ending voice, and for turning the microphone and camera on or off.
- **Design Dashboard** is for drawing and sketching, **Jira** is for tracking tasks, and **Under the Hood** keeps Controls & access, Codex Voice status, and local RAM and disk in the right-hand panel. In a narrower window it opens as a drawer.

| Male mascot | Female mascot |
| --- | --- |
| ![Humanara Conversation with the male mascot](images/pc-mascot-male.jpg) | ![Humanara Conversation with the female mascot](images/pc-mascot-female.jpg) |

### Earlier macOS preview (Apple silicon and Intel)

Preview 7 is Windows-only. The earlier Mac preview is unchanged and was not retested for this release.

[Download Humanara-Mac-0.1.0-preview.1.zip](https://github.com/rajiv-sit/humanara-downloads/releases/download/v0.1.0-mac-preview.1/Humanara-Mac-0.1.0-preview.1.zip) or read the [Mac Preview 1 release notes](https://github.com/rajiv-sit/humanara-downloads/releases/tag/v0.1.0-mac-preview.1). It requires macOS 14 or later and Google Chrome. The preview is unsigned and not notarized; you do not need to buy an Apple Developer membership to test it on your own Mac.

1. Download `Humanara-Mac-0.1.0-preview.1.zip` from the Mac Preview 1 release. To check the ZIP before opening it, run `shasum -a 256 ~/Downloads/Humanara-Mac-0.1.0-preview.1.zip` (use your actual download path if different). The expected SHA-256 is `9acc3284bf0f6c7e7efa681cd7f35ed3a65d0a595e330f7552d5199f6531a3ba`. If it does not match, do not open the file.
2. Open the ZIP in Finder, drag **Humanara.app** into **Applications**, and open it from there.
3. If macOS says it cannot verify the developer or check the app, and you trust the download and verified the checksum, follow [Apple's instructions](https://support.apple.com/en-us/102445) for **System Settings > Privacy & Security > Open Anyway**, if offered. This applies only to Humanara. Do not override an alert that says the app is damaged or harmful.
4. In Chrome, sign in on the official OpenAI page, name your companion, and allow microphone access when you're ready. Try one spoken reply and the drawing board. These steps still need confirmation on a Mac.

## Windows: from setup to your first conversation

If you have the Windows installer, follow these steps.

### 1. Open Humanara Setup

Open the installer and choose **Install**. Setup opens Humanara in your browser when it finishes.

### 2. Sign in with OpenAI

Choose **Sign in with OpenAI** and complete sign-in with your own ChatGPT account on the official OpenAI page. If the browser keeps that window open, return to Humanara to continue. If sign-in times out, close the failed sign-in window and try again from Humanara; you don’t need to reinstall.

### 3. Name your companion

Choose a name and save it. In this walkthrough, the tester chose **Canute**. Choose whatever feels right for your companion.

### 4. Choose a folder and say hello

Choose a workspace folder to start talking. After setup, the camera and microphone can start automatically if you grant the requested permissions. The microphone also needs that folder; the camera does not. Either device is optional. Use the camera and microphone buttons to turn them off. Humanara remembers your choices for the next time you open the preview.

Try, “Help me practice for my presentation.”

## Talk and build in your language on Windows

Start in the main conversation and ask, “Please speak Tamil,” if that feels more natural. You don’t need to open a dashboard just to talk. If you’re planning a design or tracking work, you can also change the written controls in **Conversation**, **Under the Hood**, the **Design Dashboard** (drawing board), and the **Jira** task board. Sketch an idea, record the next step, and ask for the progress and results in the language you’re using.

Say “Change the interface language to French,” or choose it directly in **Under the Hood → Session settings → Interface language**. Session settings appear on the right; if the window is narrow, click the gear in the top right first. Changing the interface does not translate saved titles, notes, commands, code, paths, or raw logs.

Windows Preview 7 retains **109 written interface choices**. Ask for explanations and progress in the language you prefer, whether you are talking, drawing a design, following execution Under the Hood, or tracing a task in Jira. Spoken conversation is separate: you can ask the OpenAI-powered companion to speak another language, but the written-interface list does not promise speech recognition, pronunciation, or voice quality in every choice.

<details>
<summary>All 109 written interface choices</summary>

| Language | Shown in Humanara |
| --- | --- |
| Afrikaans | Afrikaans |
| Albanian — Shqip | Albanian — Shqip |
| Amharic — አማርኛ | Amharic — አማርኛ |
| Arabic — العربية | Arabic — العربية |
| Armenian — Հայերեն | Armenian — Հայերեն |
| Assamese — অসমীয়া | Assamese — অসমীয়া |
| Azerbaijani — Azərbaycanca | Azerbaijani — Azərbaycanca |
| Basque — Euskara | Basque — Euskara |
| Belarusian — Беларуская | Belarusian — Беларуская |
| Bengali (Bangla) — বাংলা | Bengali (Bangla) — বাংলা |
| Bodo | brx — बड़ो |
| Bosnian — Bosanski | Bosnian — Bosanski |
| Bulgarian — Български | Bulgarian — Български |
| Burmese (Myanmar) — မြန်မာဘာသာ | Burmese (Myanmar) — မြန်မာဘာသာ |
| Catalan — Català | Catalan — Català |
| Cebuano — Sinugbuanong Binisaya | Cebuano — Sinugbuanong Binisaya |
| Central Kurdish (Sorani) — کوردیی سۆرانی | Central Kurdish (Sorani) — کوردیی سۆرانی |
| Chinese (Simplified) — 简体中文 | Chinese (Simplified) — 简体中文 |
| Chinese (Traditional) — 繁體中文 | Chinese (Traditional) — 繁體中文 |
| Croatian — Hrvatski | Croatian — Hrvatski |
| Czech — Čeština | Czech — Čeština |
| Danish — Dansk | Danish — Dansk |
| Dogri — डोगरी | Dogri — डोगरी |
| Dutch — Nederlands | Dutch — Nederlands |
| English | English |
| Estonian — Eesti keel | Estonian — Eesti keel |
| Filipino | Filipino |
| Finnish — Suomi | Finnish — Suomi |
| French — Français | French — Français |
| Galician — Galego | Galician — Galego |
| Georgian — ქართული | Georgian — ქართული |
| German — Deutsch | German — Deutsch |
| Greek — Ελληνικά | Greek — Ελληνικά |
| Guaraní (Paraguayan) — Avañe’ẽ | Guaraní (Paraguayan) — Avañe’ẽ |
| Gujarati — ગુજરાતી | Gujarati — ગુજરાતી |
| Haitian Creole — Kreyòl ayisyen | Haitian Creole — Kreyòl ayisyen |
| Hausa (Latin) — Hausa | Hausa (Latin) — Hausa |
| Hawaiian — ʻŌlelo Hawaiʻi | Hawaiian — ʻŌlelo Hawaiʻi |
| Hebrew — עברית | Hebrew — עברית |
| Hindi — हिन्दी | Hindi — हिन्दी |
| Hungarian — Magyar | Hungarian — Magyar |
| Icelandic — Íslenska | Icelandic — Íslenska |
| Igbo | Igbo |
| Indonesian — Bahasa Indonesia | Indonesian — Bahasa Indonesia |
| Irish — Gaeilge | Irish — Gaeilge |
| Italian — Italiano | Italian — Italiano |
| Japanese — 日本語 | Japanese — 日本語 |
| Javanese — Basa Jawa | Javanese — Basa Jawa |
| Kannada — ಕನ್ನಡ | Kannada — ಕನ್ನಡ |
| Kashmiri | ks — کٲشُر |
| Kazakh — Қазақ тілі | Kazakh — Қазақ тілі |
| Khmer — ភាសាខ្មែរ | Khmer — ភាសាខ្មែរ |
| Konkani — कोंकणी | Konkani — कोंकणी |
| Korean — 한국어 | Korean — 한국어 |
| Kyrgyz — Кыргызча | Kyrgyz — Кыргызча |
| Lao — ພາສາລາວ | Lao — ພາສາລາວ |
| Latvian — Latviešu valoda | Latvian — Latviešu valoda |
| Lithuanian — Lietuvių kalba | Lithuanian — Lietuvių kalba |
| Macedonian — Македонски | Macedonian — Македонски |
| Maithili — मैथिली | Maithili — मैथिली |
| Malay — Bahasa Melayu | Malay — Bahasa Melayu |
| Malayalam — മലയാളം | Malayalam — മലയാളം |
| Maltese — Malti | Maltese — Malti |
| Manipuri — ꯃꯤꯇꯩꯂꯣꯟ | Manipuri — ꯃꯤꯇꯩꯂꯣꯟ |
| Māori — Te reo Māori | Māori — Te reo Māori |
| Marathi — मराठी | Marathi — मराठी |
| Mongolian (Cyrillic) — Монгол (кирилл) | Mongolian (Cyrillic) — Монгол (кирилл) |
| Nepali — नेपाली | Nepali — नेपाली |
| Norwegian Bokmål — Norsk bokmål | Norwegian Bokmål — Norsk bokmål |
| Odia — ଓଡ଼ିଆ | Odia — ଓଡ଼ିଆ |
| Oromo — Afaan Oromoo | Oromo — Afaan Oromoo |
| Pashto — پښتو | Pashto — پښتو |
| Persian — فارسی | Persian — فارسی |
| Polish — Polski | Polish — Polski |
| Portuguese — Português | Portuguese — Português |
| Punjabi — ਪੰਜਾਬੀ | Punjabi — ਪੰਜਾਬੀ |
| Quechua (Cusco) — Qusqu Qhichwa | Quechua (Cusco) — Qusqu Qhichwa |
| Romanian — Română | Romanian — Română |
| Russian — Русский | Russian — Русский |
| Samoan — Gagana Sāmoa | Samoan — Gagana Sāmoa |
| Sanskrit — संस्कृतम् | Sanskrit — संस्कृतम् |
| Santali | sat — ᱥᱟᱱᱛᱟᱲᱤ |
| Scottish Gaelic — Gàidhlig | Scottish Gaelic — Gàidhlig |
| Serbian (Cyrillic) — Српски (ћирилица) | Serbian (Cyrillic) — Српски (ћирилица) |
| Sindhi — سنڌي | Sindhi — سنڌي |
| Sinhala — සිංහල | Sinhala — සිංහල |
| Slovak — Slovenčina | Slovak — Slovenčina |
| Slovenian — Slovenščina | Slovenian — Slovenščina |
| Somali — Soomaali | Somali — Soomaali |
| Spanish — Español | Spanish — Español |
| Sundanese — Basa Sunda | Sundanese — Basa Sunda |
| Swahili — Kiswahili | Swahili — Kiswahili |
| Swedish — Svenska | Swedish — Svenska |
| Tajik — Тоҷикӣ | Tajik — Тоҷикӣ |
| Tamil — தமிழ் | Tamil — தமிழ் |
| Telugu — తెలుగు | Telugu — తెలుగు |
| Thai — ไทย | Thai — ไทย |
| Tigrinya — ትግርኛ | Tigrinya — ትግርኛ |
| Tongan — Lea faka-Tonga | Tongan — Lea faka-Tonga |
| Turkish — Türkçe | Turkish — Türkçe |
| Turkmen — Türkmençe | Turkmen — Türkmençe |
| Ukrainian — Українська | Ukrainian — Українська |
| Urdu — اردو | Urdu — اردو |
| Uzbek — Oʻzbekcha | Uzbek — Oʻzbekcha |
| Vietnamese — Tiếng Việt | Vietnamese — Tiếng Việt |
| Welsh — Cymraeg | Welsh — Cymraeg |
| Xhosa — isiXhosa | Xhosa — isiXhosa |
| Yoruba — Yorùbá | Yoruba — Yorùbá |
| Zulu — isiZulu | Zulu — isiZulu |

</details>

### Choose what your companion can do

In **Under the Hood → Session settings**, the Windows preview defaults to **Full** file access and **Never ask**. **Full** runs task commands without a file sandbox, within your Windows account’s permissions. **Never ask** means Humanara won’t prompt for command approval; actions that require approval are rejected. To limit file access, pick **Workspace** or **Read**. To allow approval prompts, pick **Ask when needed**.

## Optional tools

### Drawing board

Open the drawing board, choose **Pen**, pick a color, and drag on the canvas. Sketch a lesson, a plan, or an app idea. You can keep talking while you draw.

### Under the Hood

Open **Under the Hood** while working on a project to check your current workspace, review event history, and adjust the controls for file access and approvals. Use **Session settings → Interface language** to read those controls and the other views in your [preferred written language](#talk-and-build-in-your-language-on-windows). You can stay on the main screen for everyday conversation.

### Jira board

The board starts empty. To keep track of a task, choose **New issue**, give it a title, and describe what you want to get done. Save it so you can come back to it later.

## Report a problem

If something doesn't work, [tell us on GitHub](https://github.com/rajiv-sit/humanara-downloads/issues/new). Tell us your operating system and version, what you were doing, and what happened. Anyone can read these reports, so leave out passwords, account details, and private screenshots.

## Follow the Humanara story

Visit the [Humanara website](https://humanara.web.app/) for the broader story, including our Android work and future video walkthroughs.
