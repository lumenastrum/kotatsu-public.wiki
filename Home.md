<!-- v0.8 draft: links to the new Card-Studio and Release-Notes pages; sources for those are in the pages themselves (private tree @ 6af318f73, re-check against kotatsu-public at v0.8.0). -->
<!-- sources (kotatsu-public @ 9b77b67, "Kotatsu v0.4.0"):
README.md:5-7 (tagline, "SillyTavern for writing", same characters/presets/extensions/data folder), README.md:9 (trailer link),
README.md:28-34 (what Kotatsu is, three promises), README.md:40 (what it isn't), README.md:54 (tour), README.md:36 and 145-163 (phone),
README.md:56-59 (ways to connect), README.md:165-176 (Windows install), README.md:180 (macOS/Linux from source),
README.md:233-235 (AGPL-3.0), .github/screenshots/welcome.webp, .github/screenshots/library.webp (images, served from raw.githubusercontent.com),
gh api repos/lumenastrum/kotatsu-public: issues enabled, license AGPL-3.0, latest release v0.4.0,
kotatsu-public @ e64cc1c, "Kotatsu v0.7.0": public/kotatsu/theme/wardrobe.js:45 (the "Sprites (visual novel)" look, so "no visual-novel stage" no longer holds), public/kotatsu/sprites/k-sprite-studio.js:312-327 (Generate…, uploads, packs, Touch-up)
-->

# Kotatsu

*The warm table you don't want to leave.*

Kotatsu is [SillyTavern](https://github.com/SillyTavern/SillyTavern) for writing. It has the same characters, presets, extensions and data folder, behind a calm, fast interface, with a guide who sets it up alongside you.

You bring a model (Claude, ChatGPT, an API key, or something running on your own computer). Kotatsu gives you the page: characters to write with, a persona to write as, and presets that shape how the model writes back.

![Mikan-chan's welcome tour: four steps from connecting a model to meeting your first character](https://raw.githubusercontent.com/lumenastrum/kotatsu-public/main/.github/screenshots/welcome.webp)

## Start here

**New to all of this?**
1. [Install Kotatsu](Installing-Kotatsu).
2. Follow the welcome tour. The README section [Warm from the first minute](https://github.com/lumenastrum/kotatsu-public#warm-from-the-first-minute) says what each step is for.
3. If you are not sure what a card, persona, preset or lorebook is, the [Glossary](Glossary) has four short answers.

**Already use SillyTavern?** Read [Coming from SillyTavern](Coming-from-SillyTavern). Your characters, chats, personas, presets and lorebooks carry over.

**Want more than two at the table?** [Scenes](Scenes) puts several characters in one chat.

**Want pictures in the story?** [Pictures](Pictures) draws a moment from the chat on your own ComfyUI, or with an OpenAI or Gemini key.

**Want your characters on a stage?** [Sprites](Sprites) stands them beside the story, with a face for each feeling, and turns a phone into a visual novel. Bring your own set, or draw one on your ComfyUI.

**Writing a character?** [Card Studio](Card-Studio) is a character page in chapters, with a Simple and an Advanced view.

**Who are you in the story?** [Personas](Personas) keeps yours on a shelf, gives the one you wear a page, and lets it change a little with each character.

**How was your week?** [Wrapped](Wrapped) turns your stories into cards: who you played, which models wrote for you, and the phrases they kept reaching for.

**Want it to look different?** See [Themes](Themes).

**Writing a theme or an extension?** Themes are data, with no code. Start with [Themes](Themes) and the [theme authoring guide](https://github.com/lumenastrum/kotatsu-public/blob/main/docs/theme-authoring-guide.md). For extensions, read the [extension contract](https://github.com/lumenastrum/kotatsu-public/blob/main/CONTRACT.md).

**Want to help?** See [Contributing](Contributing).

## What you will find here

This wiki covers what Kotatsu adds or changes, and what you need to get running. For everything SillyTavern already does, we link to the [SillyTavern documentation](https://docs.sillytavern.app) instead of copying it.

Pages in this wiki:

- [Installing Kotatsu](Installing-Kotatsu): the Windows installer, starting, stopping and updating, and running from source.
- [Coming from SillyTavern](Coming-from-SillyTavern): bring your data across and see what is different.
- [Scenes](Scenes): several characters in one chat, who speaks when, and the narrator.
- [Pictures](Pictures): drawing in the chat, your own ComfyUI, and drawing with an OpenAI or Gemini key.
- [Sprites](Sprites): the Sprite look on the desktop and on a phone, a background, bringing or generating a sprite set, and Touch-up.
- [Card Studio](Card-Studio): writing a character, chapter by chapter.
- [Personas](Personas): your personas, the persona studio, and variants.
- [Wrapped](Wrapped): your day, week or month as cards to save or share.
- [Themes](Themes): pick, install, share and make a theme.
- [Glossary](Glossary): short definitions of the words you will meet.
- [Release Notes](Release-Notes): what changed in each version.
- [Contributing](Contributing): send feedback, report a bug or send a change.

The [README](https://github.com/lumenastrum/kotatsu-public#readme) covers the rest of Kotatsu for now, including the connection options, the phone, bundled presets and the engineering notes.

![The cast library: character posters under the heading "Who are we meeting tonight?"](https://raw.githubusercontent.com/lumenastrum/kotatsu-public/main/.github/screenshots/library.webp)

## What Kotatsu is not

Kotatsu is not a game engine. It has no dice and no inventory screens. Those are good things, and other front-ends do them well. Kotatsu spends every pixel and millisecond on the page you are writing and the preset shaping it. Even the [Sprite look](Sprites), which stands your characters beside the story, keeps the page at the centre.

## Where to get help

- Something is broken, or a page here is wrong: [open an issue](https://github.com/lumenastrum/kotatsu-public/issues).
- What changed in each version: [Release Notes](Release-Notes), or [Releases](https://github.com/lumenastrum/kotatsu-public/releases) on GitHub.
- A thought, an idea or a problem: **Settings**, then **System**, then **Send feedback**. See [Contributing](Contributing#from-inside-kotatsu).
- A 60-second look before you install: the [trailer](https://youtu.be/9l3QbwZjmks).
