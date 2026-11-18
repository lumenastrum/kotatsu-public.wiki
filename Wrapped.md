<!-- sources (private tree, branch kotatsu @ 1.0.0 before the cut):
public/kotatsu/wrapped/k-wrapped.js (sheet: Kotatsu Wrapped, Day / Week / Month, Earlier / Later arrows, tabs Wrapped, Calendar, Report card, Face-off, Phrases; What's on the card: Show card names, Or print something else instead:, Show my latest night, Mikan-chan on the card; Save picture, Copy; Android save stays quiet until the app's Saved),
public/kotatsu/wrapped/model.js (windowFor: a day is a calendar day, a week the seven days ending on that day, a month the calendar month, a running month says "N days so far"; previousWindow: arrows against the same stretch before; report card rule and the 50% / five-reply pair rule; rating(); face-off rows and five-reply floor; phrases per 100 replies that model wrote),
public/kotatsu/wrapped/draw.js (cards painted from the running theme pack),
public/kotatsu/library/k-library.js:1520 (the library's Wrapped button),
src/endpoints/kotatsu/wrapped/engine.js (generation / reply / reroll vocabulary; plain(): $$ stand-ins, tags, tracker blocks), scan.js (reads chats, writes nothing), phrases-starter.js (the usual suspects, ten phrases),
public/script.js stampPreset() (extra.kotatsu_preset from 1.0 on)
-->

# Wrapped

Wrapped turns a day, a week or a month of your stories into cards you can save or copy. Open it with the **Wrapped** button in the library.

It reads the chats already in Kotatsu. Nothing is uploaded, nothing new is written to disk, and only the picture you save leaves the sheet.

## The sheet

Pick **Day**, **Week** or **Month** at the top. A day is a calendar day, a week is the seven days ending today (so "this week" always has a week in it), and a month is the calendar month. The arrows walk to the stretch before (**Earlier**) and back (**Later**). A month still running says how far it has run, such as "18 days so far".

The tabs under it are the cards:

- **Wrapped**: replies read, swipes, hours at the table, then your cast, the models that wrote for you and the presets they wrote under, largest first. Small arrows under the three big numbers compare with the same stretch before.
- **Calendar** (week and month): a square for each day, shaded by how much you read, your longest streak, your biggest day, and the shape of your day hour by hour.
- **Report card**: your top model, or your top model and preset once presets are known for most of the window. It is rated in mikans by the share of replies you kept on the first try: 90% or more is five, then 75%, 60% and 40%.
- **Face-off**: your top two or three models side by side (see below).
- **Phrases**: the phrases spotted (see below).

A card only appears when there is something to put on it.

## What's on the card

Before you save, **What's on the card** lets you choose:

- **Show card names**: on by default. Switch it off and the cards print "Card 1", "Card 2" and so on. **Or print something else instead:** gives the top three a nickname of your choosing.
- **Show my latest night**: the latest you were still reading, if it was after 9 PM.
- **Mikan-chan on the card**: she stands in the corner unless you take her off.

These choices last while the sheet is open and are saved nowhere.

## Saving and sharing

**Save picture** saves the card as a PNG. **Copy** puts it on the clipboard where the browser allows images there; where it doesn't, the sheet says so and you can save instead. On the Android app, **Save picture** opens Android's save screen and you pick where it goes.

The cards wear the theme you are running, so a Natsumikan card looks like Natsumikan and a pack someone else made gets a card to match.

## The face-off and phrases

The **Face-off** puts the two or three models you used most (five replies or more each) in columns: how often you kept the first try, swipes per reply, words per reply, the average wait, and phrases per 100 replies. Where one model clearly leads on a figure that has a direction, its number takes the accent colour.

**Phrases** counts the usual suspects, a list of ten familiar phrases such as "knuckles turning white", "barely above a whisper" and a character named Kaelen or Elara. When two or more models are in the window, a square beside each phrase shows how often each model wrote it per 100 of its own replies, so a model that writes more isn't counted as saying it more. The list's name is printed on the card, so two people comparing numbers know they counted the same things.

Wrapped only counts. It never changes, hides or blocks a phrase; that is the preset's job.

## How it counts

- A **reply** is a character message with something written in the window. A **swipe** is every draft beyond the first. **Kept on the first try** is the share of replies you never swiped.
- Words and phrases are counted in the story as you read it. Some presets write a tracker or status block after the story (Sola's HUD, Freaky Frankenstein's internal states) that the chat folds away; those blocks are not counted. Presets that store a stand-in for spaces are read with the spaces back.
- The same model reached through two providers is one model.
- **Presets are known from 1.0 on.** Each reply now remembers the preset it was written under; replies from older versions don't, so the presets row and the model and preset report card fill in as you play.
