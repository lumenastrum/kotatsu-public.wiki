<!-- sources (kotatsu-public @ 9b77b67): README.md:65-70 (card, persona, preset, lorebook), README.md:104 (receipt), README.md:123 (theme pack), README.md:127 (branches), README.md:141 (rails), README.md:198-206 (bridges), README.md:219 (wardrobe), README.md:54 and 20-24 (Mikan-chan is the guide in the welcome tour), public/kotatsu/theme/wardrobe.js:31-61 (what the wardrobe contains) -->

# Glossary

Short answers for the words you will meet in Kotatsu. If you know SillyTavern, these are the same ideas under the same names, plus a few of Kotatsu's own.

## The four to know first

**Card.** A character: their personality, scenario and first message, saved as a PNG or JSON file you can share.

**Persona.** You. The name and description the story knows you by.

**Preset.** The instructions that shape how the model writes: voice, pacing, length, what it is allowed to do.

**Lorebook.** Facts about a world that get pulled into the story only when they are relevant. SillyTavern calls this World Info, and Kotatsu keeps that name for its settings tab.

## Kotatsu's own words

**Bridge.** A small program inside Kotatsu that lets it write through a plan you already pay for, instead of an API key. There are two: the [Claude bridge](https://github.com/lumenastrum/kotatsu-public#the-claude-bridge) and the [ChatGPT bridge](https://github.com/lumenastrum/kotatsu-public#the-chatgpt-bridge). Each runs on your own computer.

**Branch.** A fork of a chat, made at any message. Kotatsu keeps a tree of them per character.

**Mikan-chan.** The guide who walks you through the welcome tour.

**Rail.** The panels on the left and right of the chat. The left rail holds your cast, chats and branches. The right rail holds the live preset and trackers.

**Receipt.** The exact prompt that went to the model for one reply, kept so you can see why a reply reads the way it does.

**Theme pack.** A folder of colors, fonts, layout choices and art that changes how Kotatsu looks. It has no code inside. See [Themes](Themes).

**Wardrobe.** The set of ways a message can be laid out: Card, Flat, Bubble, Script, Split bubbles, Portrait, Portrait column and Broadcast.
