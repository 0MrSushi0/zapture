# Privacy notice

Last updated: 8 December 2026

## In short

- Zapture works on your computer. Your recordings, screenshots, library and settings stay there.
- The developer receives no recordings and no personal data from Zapture. There are no accounts, no analytics, no tracking and no ads.
- Zapture connects to the internet only for two things:
  - checking for and downloading updates (GitHub)
  - downloading AI models once, if you make subtitles or turn on AI titles (Hugging Face)
- If you turn on phone access, your phone gets your captures directly from your PC, only in your own Wi-Fi.

## Who is responsible

Zapture is made by a private developer in Switzerland. The developer does not collect any personal data through Zapture.

Questions about this notice can be asked in the Issues tab of the Zapture repository on GitHub (github.com/0MrSushi0/zapture). Issues are public, so please do not write personal information there.

## What stays on your computer

The following is processed only on your computer. It is never sent to the developer:

- **Captures:** recordings, screenshots and the replay buffer, which is kept in memory until you save it. This includes the sound of your microphone and of your computer.
- **Library and settings:** names, favorites, tabs, subtitles and your settings, stored in `%APPDATA%\Zapture`.
- **App names:** the name and icon of the app in front while you capture, used to name your captures and to put them into the tabs of their apps. With "Microphone only when chosen apps are open" on, Zapture watches which apps are open. The list of installed apps is read when you choose apps and kept in `%APPDATA%\Zapture` for the next time.
- **Subtitles:** Zapture creates them on your computer. Your audio is never uploaded.
- **AI titles (off unless you turn them on):** Zapture listens to the speech and looks at pictures of a capture to write its title, all on your computer. Nothing is uploaded.
- **Log file:** `zapture.log` in the same folder holds technical messages for troubleshooting. It stays on your computer unless you share it yourself.

## Internet connections

**1. Updates**

While Zapture runs, it asks GitHub whether a newer version exists. This happens at start and every few hours, unless you turn "Check for updates automatically" off in Settings. When you choose to update, the installer is downloaded from GitHub.

GitHub, Inc. (USA) receives the technical data every internet connection needs, such as your IP address. No data about you or your captures is sent. GitHub's privacy statement applies.

**2. AI models for subtitles and AI titles**

The first time you create subtitles with a model, Zapture downloads that model from Hugging Face, Inc. (USA). When you download the AI title models in Settings, they come from Hugging Face too. Hugging Face receives your IP address and which model file is requested. Hugging Face's privacy policy applies.

**3. Bug reports**

"Report a bug" opens GitHub's page for a new issue in your web browser. Nothing is sent until you submit it yourself. The prepared text contains only the versions of Zapture and Windows.

Issues are public. Do not include personal data, passwords, or recordings of other people. GitHub's terms and privacy statement apply.

**4. Phone access (off unless you turn it on)**

With phone access on, Zapture on your PC shows your library to phones in the same Wi-Fi.

- **Pairing:** a phone connects only after scanning a code from Settings and after you click "Allow" on your PC. The code works once and for 10 minutes. The phone then keeps its own key in its browser storage. Zapture keeps the name you give the phone, so you can tell your phones apart in Settings.
- **Windows Firewall:** if Windows blocks phones, Settings offers to allow them. Zapture then adds a firewall rule that lets in only devices of your local network. Windows asks for your permission first.
- **What travels:** captures, their names and your tabs go directly from your PC to your phone in your own network. Nothing passes through the internet or through the developer.
- **No encryption:** the connection inside your network is not encrypted. Use phone access only in a Wi-Fi you trust, such as at home, and not in public Wi-Fi.
- **Control:** paired phones are listed in Settings, where you can remove them. Turning phone access off stops it completely: a phone that is open only gets told that phone access is off, then nothing answers any more.

**Data abroad**

GitHub and Hugging Face are companies in the USA and may process connection data there. The level of data protection in the USA may be lower than in Switzerland. To avoid these connections, turn off the automatic update check, do not create subtitles and do not download the AI title models.

## Recordings of other people

If your recordings show other people or let them be heard, you are responsible for using them lawfully. See the terms of use.

## How long data is kept

Everything stays on your computer until you delete it:

- Captures you delete in Zapture go to the recycle bin.
- Uninstalling removes the program, but keeps your captures folder and `%APPDATA%\Zapture`. You can delete these yourself.

## Your rights

The Swiss Federal Act on Data Protection (FADP) gives you rights such as access to and deletion of your personal data.

- **Data the developer holds:** none. The developer stores no personal data about you through Zapture, so there is nothing to hand over or delete.
- **Issues you wrote on GitHub:** you can edit or delete them yourself.
- **Connection data at GitHub or Hugging Face:** contact these companies.

You can also contact the Federal Data Protection and Information Commissioner (FDPIC).

## Changes

If this notice changes, Zapture shows the new version and asks you to accept it again.
