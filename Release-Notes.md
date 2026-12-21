<!-- sources (DRAFT for Kotatsu v0.8.0; written from the private tree between v0.7.7 (cd46e7175) and 6af318f73 because the v0.8 mirror is not cut yet. Re-check every line against kotatsu-public at v0.8.0 before publishing, and add the release date.
Labels were checked in public/kotatsu/ as cited on the pages each item links to.
Earlier versions (v0.1.0 to v0.7.7) are not written up here: the plan's "Release notes" decision (WIKI-PLAN.md section 9, item 2) is still open, and the GitHub release bodies carry only install lines.)
-->

# Release Notes

What changed in each version of Kotatsu, in plain words. Update from the pill in the top bar or with `Update.bat` (see [Installing Kotatsu](Installing-Kotatsu#updating)). Your chats, cards and settings stay as they are.

The full list of releases is on [GitHub](https://github.com/lumenastrum/kotatsu-public/releases).

## v1.1.0

- **Folders for your chats.** In the chat list, open **Folders** and choose **New folder**. Name it and tick the chats that belong there; their branches come along. The pencil beside a folder edits it, and **Remove folder** keeps every chat. Each character and scene has its own folders, and chat names never change. Chats you leave out still group themselves by name: “Trip - Day 1” and “Trip - Day 2” make **Trip**.
- **Branches open in the list.** Click the branch count on a chat to see its branches, each with its last line, without leaving the chat you’re in. A branch you give a name of its own becomes a chat of its own.
- **New Claude models:** Opus 5.6, Sonnet 5.6 and Haiku 5.5, with an API key or through Claude Code.
- **More new models:** Gemini Helium, GPT-6.1 Sol and Terra, GPT-6.2 Sol and Astra, GPT-6.3 Astra, GLM-5.4, MiniMax M4 and M4 Highspeed. MiMo 2.5 and 2.5 Pro leave the menu, because Xiaomi retired them.
- **GPT-6 models** no longer refuse a message because of stop strings, penalties or Maximum reasoning effort.
- **MiniMax** reaches its full one million tokens of context, and you can show it pictures. **DeepSeek Flash** sees pictures too.
- **Signed out of Claude Code?** Kotatsu says so and shows you how to sign in, before you send a message.
- **Settings search** shows every match it counts, including the ones that wait for another switch. While settings are open, notifications stay clear of the search field and the close button.
- **Safer chats:** a chat that fails to load is never saved over, and Continue keeps the edits you made to the last message.
- Security and reliability fixes from SillyTavern, including one for crafted file names that could delete chats.

## v1.0.8

- **Chat Translation leaves preset blocks whole.** With Chat Translation on, the blocks your preset draws keep their folded cards: Sola’s Easel, the Feeling Engine, Frankenstein’s Internal States. Tags, code, macros and pictures stay out of the translator, and only the story around them is translated, so the text inside a block stays in the language the model wrote it in. Long replies keep their paragraph breaks too. Thanks to Lore-Searcher for the report.

## v1.0.7

- **Sola V5.1 · Flame** ships Pyrxpia’s patched file: its Oath block checks your persona and your card by name. New installs get it. A copy you already have stays as it is.

## v1.0.6

- New sauces: **Sola V5.1 · Flame** and **Sola · Kindling V3.1** by Pyrxpia, regex included. Both bring a **Narration Style Guard**, off until you turn it on in the preset dock: it keeps the card's story and voices while Sola's prose style leads the narration. Flame also adds **Easel: Open World**, off by default, so the world keeps moving when you pass on a hook. Already playing with Sola V5? Your copy stays where it is.

## v1.0.5

- **Chats in other languages** can get faces in the Sprite look. In Settings → Extensions, under Character Expressions, tick **Translate text to English before classification**. Kotatsu then reads each reply through Chat Translation before it picks a face. It is off until you tick it, because it sends the few lines it reads from each reply to the translation provider you picked. See [Faces that follow the story](Sprites#faces-that-follow-the-story). Thanks to her21105 for the idea.

## v1.0.4

- **In the Sprite look**, a long reply that starts angry and ends on a quiet line no longer leaves the character on Neutral. When the ending of a long reply is unclear, Kotatsu now reads how it starts too. See [Faces that follow the story](Sprites#faces-that-follow-the-story).
- With SillyTavern's **Character Expressions** switched on, an extra sprite no longer shows behind the stage. The Sprite look draws the character by itself and does not need that extension. Thanks to her21105 for the report.

## v1.0.3

- New sauces: **Sola V5 · Flame** and **Sola · Kindling V3** by Pyrxpia, regex included. Already playing with Sola V4? Your copy stays where it is. The preset dock reads V5's new picks as they are: eight Sola minds, Length and Model Patches.

## v1.0.2

- **On phones**, opening a chat from the welcome screen no longer pops up that chat's last reply. Thanks to Targren for spotting it.

## v1.0.1

- **Tap the model icon** on a reply to see the model, the API and the preset that wrote it. Replies from before 1.0 say the preset wasn't recorded. Thanks to Targren, who asked where to find it.
- **On phones**, tap a reply's small readouts (context, cache, output, the timer) to read what a mouse would see on hover. Also Targren's ask.
- **Gemini 4 Neon** joins the Gemini models.

## v1.0.0

The 1.0 release: **Wrapped**, and pictures that feel finished.

- **[Wrapped](Wrapped)** turns a day, a week or a month into cards you can save or copy: replies read, swipes, hours at the table, your cast, your models and presets, a calendar of the days you played, a report card for your top model, a face-off between your top models, and the phrases spotted. Open it from the library. It reads the chats already in Kotatsu and sends nothing anywhere.
- Every reply now remembers the preset it was written under, so Wrapped can tell your presets apart. Replies from before 1.0 don't know theirs.
- Wrapped counts the story, not the trackers some presets write after it: a Sola or Freaky Frankenstein HUD doesn't count as words.
- **[The picture sheet](Pictures#the-sheet)** starts with what to draw, as tiles (this moment, the character, you, the place, or anything), and sizes are shapes you can see.
- **[A drawn picture](Pictures#the-picture-menu)** sits bigger in the chat with a bar to draw it again or edit its prompt, and its menu opens on the model, size and seed it was drawn with. Click the seed to copy it.
- While a picture draws, its frame already has the picture's shape, so the chat doesn't jump when it lands.
- Kotatsu keeps the cost OpenRouter reports for each reply. Nothing shows it yet.

## v0.9.6

- On the **Android app**, the backup and every export now save. Android asks where the file should go, and you pick the folder. Before this the buttons did nothing there. Thanks to Lazard96, who reported it ([#12](https://github.com/lumenastrum/kotatsu-public/issues/12)).

## v0.9.5

- **Gemini 4 Hydrogen** joins the Gemini models.
- In Settings → Appearance, **Notification size** sits on one line and says its name once.

## v0.9.4

- Prefer plain notifications? **Mikan-chan reacts to notifications** in Settings → Appearance → Wardrobe & Shell turns her panels off and brings the plain ones back. It is on by default.
- Mikan-chan's notifications no longer show a pattern of little icons across them. Thanks to Targren, who found the cause and the fix ([#11](https://github.com/lumenastrum/kotatsu-public/issues/11)).

## v0.9.3

- MiniMax works again. MiniMax retired every M2 model, so Kotatsu now talks to **MiniMax M3** and **M3.1 Flash**. A saved M2 choice moves over to M3 on its own, and their thinking shows up in the reasoning block.
- **Gemini 4 Carbon** joins the Gemini models.
- **Claude Fable 5.2** joins the Claude models.
- Typing a slash command on a phone no longer brings up a warning that an extension is covering the page.
- The Android app is smaller: about 236 MB, down from 350 MB.

## v0.9.2

- Lock your phone partway through a reply and the reply is still there when you come back, even if the connection dropped on the way.
- Mikan-chan reacts to your notifications. **Notification size** in Settings → Appearance → Wardrobe & Shell sets how big they show up (90% by default).

## v0.9.1

- The Docker image includes git now, so extensions installed there can check for updates and switch branches.

## v0.9.0

Personas get their own home. See [Personas](Personas).

- **Your personas**: a shelf beside your cast in the library, with full pictures, a page for each persona, and one tap to wear it. **All personas…** under the persona chip opens it.
- **The persona studio**: the persona you're wearing as a page. **What the model reads** shows your description with the macros filled in, and the top shows what it costs.
- **Variants**: extra lines that fold into your persona only with certain characters, in certain chats, or when a card matches. Switch them from the persona chip; your description never changes.
- Variants can live in groups, and in Advanced a joiner and a wrapper decide how they're put together.
- Switching a variant on or off partway through a chat asks first, because your next reply then sends the whole chat to your provider fresh.
- Duplicating a persona brings its variants along.
- Replace a persona's picture and the new one shows everywhere straight away.
- On a phone, the library shows two posters across, for your cast too.

## v0.8.5

- New sauces: **Freaky Frankenstein 5.6** and **Freaky Frankenstein 6 Micro** by dptgreg, regex included. Already playing with 5.4? Your copy stays where it is.
- Freaky Frankenstein 5.6 comes set up for Gemini, and the preset dock says what its author recommends for other models.
- On the **Connection** tab, each big card folds to one line that says where it stands. Folded cards stay folded and sit below the open ones.
- **Switch to** in the model menu lists what you actually use, newest first, and any provider with a key on file is on it.
- Extensions with their own popups, like Guided Generations, no longer set off the “covering the page” warning.
- **Keep it** and **Disable** now stick when an extension asks. **Settings → Extensions** lists your answers, with a switch and **Ask again**.
- Guided Generations wears your theme.
- Presets that write a fallback into a variable macro, like `{{getvar::name::None}}`, get the fallback instead of sending the macro to the model.

## v0.8.4

- In presets with named groups, like Kotatsu Nabe, you can drag a prompt into another group or onto a group’s header, and it stays there. What the preset dock shows is now the order prompts are sent in.
- A prompt on the **Unlisted** shelf has a drag handle: drag it straight into the list, and it arrives switched off. **Append** no longer sends a new prompt ahead of everything else.
- If a preset’s send order no longer matches its groups, the preset dock says so and offers **Match the list**.

## v0.8.3

- On a phone, the message edit box works the way it should: tap it and the keyboard comes up with the cursor where you tapped, scrolling through the message keeps the keyboard up, and the editor opens on the end of the message instead of the top of the next one.
- On Android, a tap in the message box puts the cursor where you tapped.
- The **Latest** pill steps aside while you edit a message, and stays readable over the story in Natsumikan.

## v0.8.2

- New sauces: **Sola V4 · Flame** and **Sola · Kindling V2** by Pyrxpia, regex included. Already playing with Sola V3? Your copy stays where it is.
- The preset dock reads Sola V4's sections and its three-way pick in Core: Agency-Lite, Embellished User or Director Mode.

## v0.8.1

- Presets that mark their sections with empty, named prompts (Voyage Universal v6 does) get those sections in the preset dock instead of one long list.
- The Windows installer asks **Sign in now?** before it opens the Claude sign-in, and Kotatsu installs fine without a Claude account. See [Installing Kotatsu](Installing-Kotatsu#windows).

## v0.8.0

### A new default look

- **Natsumikan is the default theme** on a fresh install. If you already use Kotatsu, you keep the theme you chose.
- The Natsumikan themes have new names. **Natsumikan V3** is now **Natsumikan**, the original is **Natsumikan Classic**, and **Natsumikan V2** is **Natsumikan Manga**. Kotatsu ships six themes now. See [Themes](Themes).
- Mikan-chan's welcome tour is dressed in Natsumikan's colours when Natsumikan is the theme. On a phone, the tour's sheet follows the keyboard, so the keyboard no longer covers the persona name.
- Settings buttons share one style, and each theme dresses them in its own colours.
- The message box has a soft glow along its edge, so it stands a little above the page.

### The phone becomes a visual novel

- In the Sprite look, a phone shows the chat's background, one big figure and the latest message in a text box. The box takes about a quarter of the screen. Tap the text to turn the page. Tap the name tab to show the message's details, such as edit, copy and the cache readout.
- The **History** chip brings back the whole transcript over the scene, and **Scene** puts it away.
- Messages in the Sprite look now rest as a name and text. Tap one to show its date, buttons and readouts. This works on a desktop too.
- Figures fade out more softly at the bottom.

See [Sprites](Sprites#on-a-phone).

### A background behind the Sprite view

- Choose **Background** in the chat header to pick one of this chat's images, upload your own, or choose **No background**.
- In Pictures, a picture's menu has **Use as background**.
- The background shows in the Sprite look only. The other looks keep the theme's backdrop.

See [A background](Sprites#a-background).

### Card Studio, rebuilt

- A character is now one page in chapters: who they are, how it begins, how they look, how they talk and their world, with **Under the hood** for the prompt levers.
- **Simple** and **Advanced** views. Simple shows what most cards need. Advanced shows every field. Anything in Advanced that is steering the model is named in Simple, so nothing works behind your back.
- The first message is shown the way the chat will show it, in your theme and message look, with arrows between openings.
- The looks chapter has large tiles you can page through, a **Bust** and **Full body** switch, and **Fix holes** on the hero.
- A strip says what to write next, and the token count at the top breaks down what the card costs.

See [Card Studio](Card-Studio).

### Better sprite sets

- A resting face in a character's look, such as `grin, confident`, now stays on the neutral face only. Sadness, anger and the other feelings no longer inherit the smirk.
- When the look has a resting face, sadness, anger and surprise repaint with the larger **Flush** mask, which stops the resting mouth from carrying over.
- Cutting a drawing out no longer punches holes in a bright eye highlight that happens to match the background colour.

See [Generate a set](Sprites#generate-a-set).

### Send feedback

- **Settings, System, Help, Send feedback** opens a new GitHub issue with your words already filled in. You can add diagnostics, which you can read and edit first. They never hold your chats, names or keys. Nothing is sent until you press Submit on GitHub.

See [Contributing](Contributing#from-inside-kotatsu).

### On a phone

- The keyboard now sits under the message box instead of covering the page.
- The top bars slide away while you read and come back when you scroll up.
- Tap the story, or pull it down, to put the keyboard away.
- A phone held sideways gets its story back.
- Settings opens on **Close** instead of the search box, so the keyboard stays down. The row of tabs fades at the edge to show that it scrolls, and scrolls to the tab you are on.

### Fixes and small changes

- The Connection tab sorts its cards by what you have set up. Claude Code leads only when you use it. A Claude Code that is not installed shows its problem and how to fix it, and nothing else.
- The welcome tour's Connect step starts on the way in that fits your computer. Without Claude Code installed, it starts on **An API key**.
- The search bar at the top, which did nothing, is gone. The chat title moves into the top bar on wide windows, and the scene banner scrolls with the story. The **Scene** chip in the header shows it again.
- Prompt caching: choosing a local server no longer leaves semi-strict merging switched on for the hosted providers you pick afterwards. The cache marker is also kept in the right place when a merge renumbers messages.
- Cache writes are counted for OpenRouter's Claude, so a first turn that fills the cache no longer reads as **Busted**.
- Tags with a background colour and no text colour get readable text on light themes.
- **New Entry** in a lorebook scrolls to the entry it adds, which matters most on a phone.
- A page address with extra text after it (such as `/?x=1`) no longer breaks the lorebook's **New Entry** button.
