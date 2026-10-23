<!-- v0.8 changes (private tree @ 6af318f73; re-check against kotatsu-public at v0.8.0): public/kotatsu/settings/registry-data.js:188-240 (ten tabs, Pictures was missing from this table since v0.6), :2653-2666 (Settings → System → Help → Send feedback), public/kotatsu/theme/wardrobe.js:45 (Sprites (visual novel)), public/kotatsu/library/k-library.js:383 (Edit card) -->
<!-- sources (kotatsu-public @ 9b77b67, "Kotatsu v0.4.0"):
README.md:28 (Kotatsu is a fork of SillyTavern, AGPL-3.0), README.md:33 (promise: presets, extensions, cards, themes, data folder carry over),
README.md:104 (presets: sections, receipts, byte-for-byte load), README.md:106-112 (extension contract, stress test, fixes, still-open overlap, Chromium only),
README.md:114-120 (copy data/, what carries over, branches adopted on first open, leave ST code and config.yaml),
README.md:122-127 (themes are data, message styles, one settings window, branch tree and Ctrl+Shift+B),
README.md:137-143 (prebuilt bundle, layout, rails, shortcuts), README.md:204-206 (ChatGPT bridge), README.md:198-200 (Claude bridge),
README.md:218-226 (what was replaced: branches, themes, shell, renderer, prompt manager, library, metrics, boot),
docs/data-contract.md:3 (an existing ST data/default-user drops in unchanged and stays openable by stock ST), :601 (the .jsonl files are the sole source of truth), :569-607 (Kotatsu state lives in dotfolders, rebuildable, deleting one never loses a message),
docs/data-contract.md:539-552 (§6.4 stock theme files),
docs/theme-authoring-guide.md:554-555 (Import button is for old SillyTavern theme files),
CONTRACT.md:9-10 (frozen totals), :579,586-592 (extension tiers: per-user in data/<user>/extensions, global in public/scripts/extensions/third-party),
public/kotatsu/settings/registry-data.js:185-231 (the nine Settings tabs),
default/config.yaml:40 (port 8000)
-->

# Coming from SillyTavern

Kotatsu is a fork of [SillyTavern](https://github.com/SillyTavern/SillyTavern). It reads the same data folder, runs the same extensions and keeps the same preset format. What changes is the page around them.

This page covers what is different and how to bring your data across. For anything Kotatsu has not changed, the [SillyTavern documentation](https://docs.sillytavern.app) is still the reference.

## Does my data carry over?

Yes. Copy your SillyTavern `data/` folder into Kotatsu. Characters, chats, personas, presets and lorebooks carry over unchanged.

Everything Kotatsu adds lives in dot-folders (for example `chats/<character>/.kotatsu/`). Your chat `.jsonl` files stay the source of truth, and Kotatsu can rebuild its own folders from them. Deleting one of its dot-folders never loses a message. That also keeps the way back open: the data folder is designed so stock SillyTavern can open it again.

The formats are pinned in the [data contract](https://github.com/lumenastrum/kotatsu-public/blob/main/docs/data-contract.md).

### How to copy it

1. Close Kotatsu. Close SillyTavern too, so nothing is writing to the files you are copying.
2. Copy the contents of your SillyTavern `data/` folder into Kotatsu's `data/` folder.
   - On a Windows install that is `Documents\Kotatsu\data`.
   - When you [run from source](Installing-Kotatsu#macos-and-linux), it is `data/` inside your clone.
3. Start Kotatsu. Branches you made in SillyTavern are found and adopted the first time you open them.

Copy, don't move. Keep your original folder until you are sure everything is where you expect it.

Copy your user data only. Leave SillyTavern's code and its `config.yaml` where they are. Kotatsu has its own.

### What to check after copying

- **Global extensions.** Extensions installed for all users live in SillyTavern's code folder (`public/scripts/extensions/third-party/`), not in `data/`. Extensions installed for your own user live in `data/<user>/extensions/` and do come across. Reinstall the global ones in Kotatsu.
- **Your `config.yaml`.** Settings such as the port, whitelist and server plugins stay with SillyTavern. Kotatsu starts from its own defaults.
- **Themes.** Your old theme files are copied with the rest of `data/`, but Kotatsu's own themes are theme packs, a different format. See [Themes](Themes).

## Running both

Kotatsu and SillyTavern both default to port 8000. If you want them open at the same time, change `port` in one of the two `config.yaml` files. Keep one program at a time pointed at one data folder.

## What is different

The short version: the interface is new, and the engine underneath keeps SillyTavern's formats.

| In SillyTavern | In Kotatsu |
|---|---|
| A row of top-bar drawers | One settings window with tabs and search. The tabs are Connection, Personas, Appearance, Chat & Messages, Streaming & Input, World Info, Extensions, Pictures, Scripting & Tools and System. Open it with the gear at the top right. |
| A character list in a drawer | A cast library with posters, and a [card studio](Card-Studio) that is a character page in chapters. |
| A flat prompt list | A prompt list grouped into sections, in a right-hand rail. Toggles say what they do. |
| Working out the prompt from your settings | A **receipt** for every reply: the exact prompt that went to the model. |
| Checkpoints and the Timelines extension | A branch tree stored per character, and a branch map (`Ctrl+Shift+B`). Renaming a chat does not break its links. |
| Themes as a blob of custom CSS | Theme packs: colors, fonts, layout and art as data, with no code inside. See [Themes](Themes). |
| One message layout | Message looks: Card, Flat, Bubble, Script, Split bubbles, Portrait, Portrait column, Broadcast and Sprites (visual novel). See [Themes](Themes#change-how-messages-look). |
| A message-metrics extension | Token usage captured by Kotatsu itself and stored on the message, shown in an on-demand metrics bar. |
| Webpack rebuilds the front end on every launch | The front-end bundle is prebuilt. |
| Update with `git pull` or the launcher | An update pill in the top bar, and `Update.bat`. See [Installing Kotatsu](Installing-Kotatsu#updating). |

Kotatsu also adds things SillyTavern does not have:

- A guided first-run tour with a character, Mikan-chan, who sets things up alongside you. See [Warm from the first minute](https://github.com/lumenastrum/kotatsu-public#warm-from-the-first-minute) in the README.
- A built-in bridge to your Claude subscription, and one to your ChatGPT Plus or Pro plan. See [The Claude bridge](https://github.com/lumenastrum/kotatsu-public#the-claude-bridge) and [The ChatGPT bridge](https://github.com/lumenastrum/kotatsu-public#the-chatgpt-bridge) in the README.
- A phone mode with QR pairing. See [On your phone](https://github.com/lumenastrum/kotatsu-public#on-your-phone) in the README.
- A built-in Browse Characters view for [Chub](https://chub.ai).
- **Send feedback** in Settings → System, which opens a GitHub issue with your words already in it. See [Contributing](Contributing#report-a-bug-or-ask-for-something).

### Layout and shortcuts

Kotatsu has a left rail for your cast, chats and branches, a right rail for the live preset and trackers, and a chat header where the title is the chat switcher.

| Shortcut | Does |
|---|---|
| `Ctrl+\` | Collapse or open the left rail |
| `Ctrl+Shift+\` | Collapse or open the right rail |
| `Ctrl+Shift+B` | Open the branch map |

## Extensions

Kotatsu keeps your extensions working on purpose. The surface they reach into is frozen in [`CONTRACT.md`](https://github.com/lumenastrum/kotatsu-public/blob/main/CONTRACT.md): 26 DOM IDs, 146 `getContext()` keys, 104 events, 15 core module paths and 8 `/api/extensions/*` routes. Kotatsu may add to that list. It does not remove or rename anything on it without revising the file.

A stress test loaded 25 popular extensions at once, plus three layout-takeover extensions one at a time. It produced no JavaScript errors caused by Kotatsu. It did find places where extensions and Kotatsu's layout disagreed, and those are fixed:

- The top bar sits at SillyTavern's own layer, so extension layers that expect to sit under it do.
- Wide popups size the way stock does, and the right rail steps aside for extension panels docked to the screen edge.
- Extensions that mount their own drawer in SillyTavern's top bar get a tab in the right rail.
- An extension that takes the chat out of Kotatsu's frame, or covers the page, is named in a notice with a **Disable and reload** button.

Still open: two extensions that dock panels into the same right margin can overlap each other. The stress test ran in Chromium only.

If an extension misbehaves, [open an issue](https://github.com/lumenastrum/kotatsu-public/issues) with the extension's name and link.

## Presets

Presets keep their format. Real-world presets load byte-for-byte unchanged through the prompt pipeline, and Kotatsu's own tests hold two community presets to that. What changes is how you see them: sections, honest toggles, and a receipt for each reply.

Kotatsu bundles a few presets, with their authors' permission. See [Bundled presets and credits](https://github.com/lumenastrum/kotatsu-public#bundled-presets-and-credits) in the README.

## Next

- [Themes](Themes)
- [Glossary](Glossary)
- [Installing Kotatsu](Installing-Kotatsu)
