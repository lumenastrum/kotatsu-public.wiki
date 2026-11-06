<!-- sources (Kotatsu v0.9.0, private tree @ 73a0d8708 + the 0.9.0 bump; re-checked against kotatsu-public at v0.9.0 after the cut):
public/kotatsu/library/k-library.js:1431-1450 (the "Your cast · Your personas · Browse Characters" switch), :1516-1534 (the personas hero, New persona), :538-540 (Wear / Wearing on a poster),
public/kotatsu/library/k-persona-shelf.js:351 (Persona settings), public/kotatsu/library/k-persona-sheet.js:316, :395-399 (Wearing, Wear <name>, "Editing puts this persona on first."),
public/kotatsu/shell/components/k-persona-menu.js:363-378 (Variants rows on the chip), :466 (All personas…),
public/kotatsu/studio/k-persona-studio.js:195-200 (chapters and their levels), :760 (tokens in prompts here / in every prompt), :789-790 (Replace image, Rename…), :852-853, :873-876, :982 (variant buttons and triggers), :1005-1017 (Joiner, Wrapper, Back to the default), :1082 (Folded in here), :1096 (See what the last prompt actually sent), :1124-1130 (Duplicate, Persona settings link),
public/kotatsu/library/variant-cache.js:96-101 (the mid-chat question and its buttons),
docs/persona-gallery-v0.md (design intent; not cited as a source of labels).
The wiki uses Aki as the example persona.
-->

# Personas

A persona is you: the name and description the model reads as the person on your side of the story. Kotatsu keeps them on a shelf in the library, gives the one you're wearing a page of its own, and lets a persona change a little depending on where you are. Everything is saved where SillyTavern keeps personas, so they work in stock SillyTavern too.

## Your personas

Open the library and choose **Your personas** in the switch beside **Your cast**. You can also choose **All personas…** at the bottom of the persona chip.

Every persona has a poster with its full picture. The one you're wearing says **Wearing**; the others say **Wear**. Posters also show how many variants a persona has, and how many of them apply in the chat you have open.

- Choose a poster to open its page: the picture, the description, where it goes in the prompt, what it's tied to, and its token count. Use the arrows (or ← and →) to flip through your personas.
- Choose **Wear** on that page to put the persona on.
- The pencil on a poster opens the persona in the studio. Editing puts the persona on first, because the studio always edits the persona you're wearing.
- **New persona** makes a fresh one and opens it in the studio.
- **Persona settings** opens the full SillyTavern persona panel, for backup, restore and usage stats.

Search and sort (A to Z or Z to A) work the same as for your cast. If the open character has personas tied to it, they come first.

On a phone the shelf shows two posters across.

## The persona studio

The studio is a page for the persona you're wearing. The top shows how many tokens it adds, such as **87 tokens in every prompt** (or **in prompts here** when variants apply), **Simple** and **Advanced**, and **Done**. It saves as you type.

Beside the chapters are the picture, **Replace image** and **Rename…**.

The chapters:

1. **Who you are**: your description. `{{user}}` becomes your name.
2. **When you're different**: your variants (see below).
3. **What the model reads**: your description and any variants that apply here, exactly as they will arrive, with the macros filled in, and where it lands. In a chat, **See what the last prompt actually sent** opens the prompt tracker on the persona.
4. **Where it goes** (Advanced): where in the prompt your description is placed, and at what depth.
5. **What it's tied to**: the chats and characters that put this persona on by themselves, and the default persona.

**Under the hood** (Advanced) has **Duplicate**, **Delete** and the rules every persona shares.

## Variants

A variant is a short block that folds into your persona only where it belongs. Aki might be the ship's cook in one story and a bookshop regular in another, with the same description underneath.

Choose **Add a variant** in **When you're different**. Each variant has a name, its text, a switch, and **When** it applies:

- **Always (switch it on and off by hand)**
- **With certain characters or scenes**
- **In certain chats**
- **When the character's card matches** a word or phrase (or a `/regular expression/`)

A variant that applies in the open chat says **On here**, and **What the model reads** lists it under **Folded in here**. Variants are added after your description, in the order you list them. Your description itself never changes, so turning every variant off gives you exactly what you wrote.

**Add a group** gathers variants under one switch and one **When**. Inside an open group, each variant still follows its own switch and **When**.

In **Advanced**, the **Joiner** goes between your description and each variant (`\n` is a new line), and the **Wrapper** goes around the variants, with `{{PROMPT}}` where they go. **Back to the default** puts both back.

### From the persona chip

The persona chip lists your variants under **Variants**, each with a switch. A dot means the variant applies in this chat.

Switching a variant on or off partway through a chat asks first (**Switch it on** or **Not now**): it changes your persona mid-story, so your next reply sends the whole chat to your provider fresh instead of reusing what it already has. That reply costs more and may be slower; after it, things are back to normal.

Duplicating a persona copies its variants too.
