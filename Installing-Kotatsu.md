<!-- sources (all line numbers are kotatsu-public @ 9b77b67, "Kotatsu v0.4.0"):
README.md:165-196 (Windows install, unattended flags, folder, updating, running from source),
README.md:169 (no Claude subscription needed), README.md:182-184 (update pill, Update.bat),
Install Kotatsu.bat:4-10 (what the installer does, usage line), :13-14 (mirror URL, default folder Documents\Kotatsu), :25 (folder argument), :50 (old Node is replaced), :98-156 (Claude Code step is optional, skipped on N, failures fall through), :162-163 (re-running updates an existing install), :166 (folder exists but is not an install), :173 (download failed), :181 (Desktop shortcut points at Start.bat),
Start.bat:11-13 and :39-47 (in-app restart relaunches), :21-27 (dependencies install only when package-lock.json changed), :30-32 (bundle built only if missing), :56-60 (crash holds the window open),
Update.bat:8,28,31 (git pull --ff-only; message when it cannot fast-forward),
start.sh:3-9 and :59 (macOS/Linux launcher twin of Start.bat, same restart loop),
default/config.yaml:40 (port 8000), :6 (listen: false), :20-22 (browserLaunch enabled),
src/endpoints/kotatsu/update.js:16-35 (update only runs when origin is lumenastrum/kotatsu-public), :48 and :368 (checks cached for six hours),
package.json:105-107 (node >= 20), :123-125 (kotatsu.version 0.4.0)
-->

# Installing Kotatsu

Kotatsu installs with one file on Windows. On macOS and Linux you run it from source.

You do not need a Claude subscription to install or use Kotatsu. An API key, a ChatGPT plan or a local model works as well. You pick the way in during the first-run tour.

## Windows

1. Download [`Install-Kotatsu.bat`](https://github.com/lumenastrum/kotatsu-public/releases/latest/download/Install-Kotatsu.bat) and double-click it. It is also attached to every [release](https://github.com/lumenastrum/kotatsu-public/releases/latest).
2. The installer checks for Node.js 20 or newer and for git. If either is missing, it installs it for you. Kotatsu itself installs for your user only; if a missing program has to be installed first, Windows may ask for permission.
3. It offers to connect a Claude Pro or Max plan and asks **Set up Claude Code now? [Y/N]**. This step is optional, and it needs a paid Claude account. No account, or not sure? Answer **N**.
   - Answer **Y** and it sets up [Claude Code](https://claude.ai/code), then asks **Sign in now? [Y/N]**. **Y** opens a browser window to sign in; there is no API key to manage. **N** goes on without the Claude plan connection.
   - Changed your mind while the browser is open? Close the browser tab, press Ctrl+C in the installer window, then answer **N** to "Terminate batch job". Kotatsu still installs.
   - Answer **N** and it skips Claude Code. The install finishes either way, and you can add Claude Code later.
4. Kotatsu lands in `Documents\Kotatsu`. A shortcut appears on your Desktop. Your browser opens on the first start, and the welcome tour begins.

The first start installs Kotatsu's dependencies before the browser opens. Next time, use the Desktop shortcut.

Your chats, characters and settings live in `Documents\Kotatsu\data`. Updates never touch that folder.

### Choosing the folder, or skipping questions

The installer takes optional arguments, handy for an unattended install:

```
"Install-Kotatsu.bat" [folder] [/nolaunch] [/claude or /noclaude]
```

- `folder` installs somewhere other than `Documents\Kotatsu`.
- `/nolaunch` installs without starting Kotatsu.
- `/claude` or `/noclaude` answers the Claude Code question up front.

### If the installer stops

- **"Node.js or git still isn't available in this window."** The installer put them on your computer, but this window cannot see them yet. Close it and run the installer again. If it keeps stopping, install [Node.js LTS](https://nodejs.org) and [Git](https://git-scm.com) by hand, then run it again.
- **"... exists but is not a Kotatsu install."** Something else is already in the install folder. Move it away, or pass a different folder.
- **"Download failed."** Check your connection and run the installer again.
- **Claude Code did not install, or did not sign in.** Kotatsu is installed without the Claude plan connection. To add it later, install Claude Code, run `claude auth login`, then start Kotatsu again. Or choose another connection in the tour.
- **Kotatsu stops with an error code.** The Kotatsu window stays open when that happens, so you can read the message. Include that text if you [open an issue](https://github.com/lumenastrum/kotatsu-public/issues).

Running the installer again on an existing install updates it.

## Starting and stopping

Double-click the **Kotatsu** shortcut on your Desktop (it runs `Start.bat` in the install folder). Kotatsu runs on your own computer and opens in your browser at `http://localhost:8000`. By default it answers only on that computer; to reach it from your phone, see [On your phone](https://github.com/lumenastrum/kotatsu-public#on-your-phone) in the README.

To stop it, close the Kotatsu window.

## Updating

A pill appears in the top bar when a new release is out. Click it, wait, then click **Restart Kotatsu**. Kotatsu checks for new releases from time to time; it does not check on every start.

You can also double-click `Update.bat` in the install folder. It pulls the newest release and starts Kotatsu. If it says it could not fast-forward, you have changed a file Kotatsu tracks. Put that file back, or ask in an issue.

The update pill and `Update.bat` only work on an install that came from the release repository, `lumenastrum/kotatsu-public`. The installer sets that up.

Your `data` folder is not part of the release, so updates leave it alone.

## Android

Kotatsu runs on Android 9 or newer (64-bit phones) as an app. The whole of Kotatsu runs on the phone: the server, your characters and your chats.

1. On the phone, download [`Kotatsu-Android.apk`](https://github.com/lumenastrum/kotatsu-public/releases/latest/download/Kotatsu-Android.apk) from the latest release.
2. Open it. Android asks whether your browser may install apps; allow it for this install.
3. Open **Kotatsu**. The first start unpacks Kotatsu onto the phone, which takes a moment, with Mikan-chan keeping you company. Android may ask whether Kotatsu can send notifications: the notification keeps Kotatsu running while you switch apps.

**What connects on a phone.** An API key (DeepSeek, Kimi, GLM, OpenRouter and the rest), or a model running on another machine on your network. Claude Code and ChatGPT plans run through programs that need a computer, so they don't work in the Android app; to use them from your phone, pair your phone with Kotatsu on your computer instead ([On your phone](https://github.com/lumenastrum/kotatsu-public#on-your-phone) in the README).

**Updating.** Download the new `Kotatsu-Android.apk` from the latest release and open it. It installs over the one you have, and your characters and chats stay.

**Where your data lives.** Inside the app's own storage on the phone. Uninstalling the app deletes it, so export what you want to keep first. From v0.9.6 the backup and every export open Android's own save screen, where you choose the folder.

## macOS and Linux

There is no installer for macOS or Linux yet. Readers have it working on both: macOS against a local OpenAI-compatible server, and Linux out of the box.

You need Node.js 20 or newer and git.

```
git clone https://github.com/lumenastrum/kotatsu-public.git
cd kotatsu-public
npm install
npm run build:lib
npm start
```

Then open `http://localhost:8000`, or whatever port your `config.yaml` says. Your data lives in `data/` inside the clone.

`start.sh` is the launcher the in-app **Restart Kotatsu** button is built for: it restarts Kotatsu when asked. Under plain `npm start`, close Kotatsu and start it again yourself.

## Next

- The welcome tour, step by step: [Warm from the first minute](https://github.com/lumenastrum/kotatsu-public#warm-from-the-first-minute) in the README.
- [Coming from SillyTavern](Coming-from-SillyTavern): bring your data across.
- Ways to get replies: the tour's first step in the README lists them, and [The Claude bridge](https://github.com/lumenastrum/kotatsu-public#the-claude-bridge) and [The ChatGPT bridge](https://github.com/lumenastrum/kotatsu-public#the-chatgpt-bridge) cover the two subscription options.
