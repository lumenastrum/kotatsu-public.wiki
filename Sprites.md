<!-- v0.8 additions. Sources are the private tree @ 6af318f73, because the v0.8 mirror is not cut yet. Re-check every line against kotatsu-public at v0.8.0 before publishing:
public/kotatsu/sprites/k-sprite-stage.js:36 (THEATRE_QUERY "(max-width: 600px)"), sprites/theatre.js:72-111 (a tap turns the page; links, buttons, selections keep their taps), sprites/k-vn-history.js:83-94 (History / Scene chip, back to the scene on send and on chat change), css/sprites.css:2653 (the box is 26% of the visible height), css/sprites.css §8-9, shell/keyboard.js,
public/kotatsu/sprites/k-backdrop-chip.js:132-165 (Background chip, panel, "Place" tag, Upload an image, No background, the empty-state sentence), sprites/backdrop.js, pictures/k-picture-menu.js:276-277 (Use as background),
public/kotatsu/studio/manifest.js:155-265 (chapter titles), studio/k-card-studio.js:1172-1182 and 1623 (Simple strip and Advanced grid in the looks chapter), :1530-1555 (Sprite / Card art, feeling arrows, Fix holes), sprites/k-sprite-studio.js:48 (Bust / Full body), :610-620 (Add pictures…), :640-680 (strip: Draw the missing N…, Draw a new set…, Touch-up…, Add), :756-770 (grid: Generate…, Import a pack (.zip), Touch-up…, Touch-up bust…), :102 (a bust is not checked for side edges),
src/endpoints/kotatsu/pictures/sprite-graphs.js (isFaceTag, lookForExpression, MOUTH_LABELS, defaultMask), sprite-runs.js (the neutral keeps the look as written; the cut protects the features mask), public/kotatsu/sprites/pixels/cut.js (keyCut protect), css/sprites.css (the shorter, eased fade at the foot of a figure),
docs/vn-theatre-v0.md and docs/stage-backdrop-v0.md (design intent; not cited as a source of labels).
-->
<!-- sources (kotatsu-public @ e64cc1c, "Kotatsu v0.7.0"; the lines for the Sprites tab are superseded by the v0.8 block above):
public/kotatsu/theme/wardrobe.js:45 (message look "Sprites (visual novel)"), public/kotatsu/settings/registry-data.js:467-479 (Settings → Appearance, group "Wardrobe & Shell", setting "Messages"),
public/kotatsu/sprites/k-sprite-stage.js:32-35 (the look draws only in Kotatsu's own layout), :82 (the narrator is never on the stage), :205-209 (only characters with a set), :311-325 (the bench, labelled "Bench"), :172-200 and :228 (phone spotlight),
public/kotatsu/sprites/stage-model.js:9-17 (Stage, Duet, Wings, home wings, seats move only when a reply has finished), :23 (no stage below a minimum wing width), :57-69 (bust vs full body, cropFor: a full body is shown knees up), :137-138 (stageMode), :142-158 (FRAMING_PINS, pickFraming: bust in Stage and Duet, full body in the Wings, else the set the card has),
public/kotatsu/shell/rail-collapse.js:239-251 (in the Sprite look the side panels start closed and an open one floats over the stage),
public/kotatsu/sprites/expressions.js:1-14 (local classifier, finished messages only, only characters with a sprite set, first use downloads its model), public/kotatsu/sprites/expression-model.js:1-11 and :42-64 (28 labels, LABEL_PARENT stand-ins),
default/config.yaml:302-306 (extensions.models.autoDownload, classification model),
public/kotatsu/sprites/sprite-sets.js:1-9 and :28-35 (stock folder characters/<name>, expression overrides), :88-100 (bust subfolder), :146-190 (upload, delete, pack through stock's routes),
public/kotatsu/studio/k-card-studio.js:86-98 (Sprites tab), :729-737 (edit mode only: "Once the card is created, its sprites can be added here."),
public/kotatsu/sprites/k-sprite-studio.js:31 (Auto, Bust, Full body), :36 (main nine), :44-75 (pixel checks and their words), :292 (Full body: … · Bust: …), :310 (lead), :312-331 (Generate…, Add images…, Import a pack (.zip), Touch-up…, Touch-up bust…, Show the main nine / Show all 28), :357 (Shows …), :365-368 (Upload, Replace, Delete), :378-381 (Height on stage, Vertical position, Face position, Face zoom), :398-403 (Framing on stage and its hint), :413 (Reset),
public/kotatsu/sprites/framing.js:1-19, :25, :34 (framing saved on the card, travels with it),
public/kotatsu/sprites/k-sprite-generate.js:680 (empty look line), :685-690 (Generate sprites, Close (the run keeps going)), :720-723 (Cancel, Discard, Discard this run?), :726-749 (Draw masters, Draw 2 more, Use my own…, Use this master, Use this face box, Paint the expressions, Touch-up full body…, Touch-up bust…, New set, Save onto the card, Save again, Start over), :762-769 (ComfyUI not answering: Set up ComfyUI, Check again; keys cannot draw a sprite set), :772-806 (Engine, Who they are and what they wear, Leave out, LoRAs, Masters to draw, What this engine needs), :817-818 (masters lead), :853 (face box lead), :866-918 (Mask: Features, Flush; Tool: Brush, Eraser, Mark; Size; Clear marks; Reset masks; Expressions with mild / strong and features / flush), :940-942 (review lead), :975-976 (New seed, Try mild / Try strong), :983-986 (ended runs, files stay in the character's images folder), :17-18 and :210-226 (closing never stops a run, reopening reconnects),
public/kotatsu/sprites/generate-model.js:29-33 (engines and their hints), :36-42 (GATE_WORDS), :45-52 (steps), :89-93 (clean badge), :100-110 (needs words: found, missing: needed, not installed (optional), could not check),
public/kotatsu/sprites/pixels/gates.js:10-19 and :63-78 (the master gate),
src/endpoints/kotatsu/pictures/sprite-graphs.js:51-110 (ENGINES: Anima base, Anima turbo and Kroma; turbo and Kroma take no negative), :113 (embarrassment uses the flush mask), :174-196 (spriteNeeds; the face model listed once the node is there), :204-206 (hasFaceDetector: the node and its model), :246-261 (face detector UltralyticsDetectorProvider with bbox/face_yolov8m.pt),
src/endpoints/kotatsu/pictures/sprite-runs.js:1-17 (stages and run folder), :60 (default expressions), :383-434 (start: needs checked first, ComfyUI not answering), :418 (run folder under the character's images folder), :425 (detector used when the node and its model are present; a failing detector falls back to the Face step), :447-477 (own master upload), :544-566 (save: full body in the folder, bust in bust/, raw drawings in .kotatsu/raw, replaces the same label),
src/endpoints/kotatsu/sprites/index.js:1-23 (Touch-up: PNG only, the original kept once in .kotatsu/touchup-original),
public/kotatsu/sprites/k-sprite-touchup.js:1-16, :549-590 (keys), :616-721 (Touch-up labels: Save, Save all, Save all and close, Discard, Keep editing, Wand, Lasso, Smart brush, Restore, Erase, Pan, Apply to matching sprites, Brush, Tolerance, Background, backdrops, Suspects, Alpha, Compare to raw, Fit, 100%, Undo, Redo, Keep figure, Revert, Sync body to matching sprites, the no-raw line, Not editable here (not PNG)),
public/kotatsu/sprites/pixels/touchup.js:25-55 and :76-139 (wand, and a shadow on the background), :301 (suspects), public/kotatsu/sprites/touchup-set.js:231-275 (sync body, keep figure),
licence: https://huggingface.co/circlestone-labs/Anima (CircleStone Labs Non-Commercial License, read 2026-10-12).
Turbo master pass rate (3 of 7): from a live run on the v0.7.0 release candidate.
-->

# Sprites

Sprites put your characters on a stage beside the story, the way a visual novel does. Each character has one picture per feeling, and the stage shows the face that fits the latest message. You can bring your own set, or draw a whole set on your own ComfyUI from one drawing.

## What a sprite set is

A sprite set is a folder of transparent pictures, one per expression: `neutral.png`, `joy.png`, `anger.png` and so on. The names are the 28 feelings SillyTavern's expression classifier knows.

The folder is SillyTavern's own sprite folder, in your data folder under `characters`, named after the character: `characters\<name>\`. A set made in Kotatsu works in stock SillyTavern, and a set made for SillyTavern works here.

A character can have two sets of the same drawing: a full body in `characters\<name>\`, and a bust in `characters\<name>\bust\`. [Generate a set](#generate-a-set) makes both. A set you bring yourself can be either framing.

A set does not need all 28. When a feeling has no picture, the stage uses the closest one there is: anger stands in for annoyance, joy for amusement, and neutral for anything else. With no neutral either, the card's art shows.

## On the stage

### Turning on the Sprite look

1. Open Settings, then **Appearance**.
2. In the **Wardrobe & Shell** group, set **Messages** to **Sprites (visual novel)**.

The chat column floats over a stage, and every character with a sprite set stands beside it. The side panels start closed in this look. One you open floats over the stage instead of pushing the chat aside. Your usual panel layout is not changed: choose another look and the panels come back as they were.

Some themes pin a message look. While one does, you cannot choose Sprites (see [Themes](Themes#change-how-messages-look)).

### One-on-one chats and scenes

- **A one-on-one chat** puts the character on one side of the column.
- **A scene with two characters** puts one on each side.
- **A scene with three or more** fills both sides. Characters alternate sides in seating order, and nobody crosses the column. Each side has a front seat and a back seat. The rest wait on the **Bench**, as small faces in the top corner of their side.

The character who is speaking stands in front on their side, lit and slightly raised. The others dim. When someone on the bench speaks, they take a seat once their reply has finished, and whoever on that side spoke least recently goes to the bench. Seats never move while a reply is being written. The bottom of a standing figure fades into the message box, with a short, soft fade so the legs stay solid.

See [Scenes](Scenes) for setting up a scene and choosing who speaks.

### Messages at rest

In the Sprite look, a message at rest shows its name and its text and nothing else. Click or tap a message to bring up its date, number, the **…** and pencil buttons, the timer and token readouts and the cache bar. Click or tap again to tuck them away. Hovering with a mouse, or moving to a message with the keyboard, shows them too.

### A background

The stage can have a picture behind the characters. It shows only in the Sprite look. In every other look the page keeps the theme's calm backdrop, so the text stays clean. Kotatsu remembers the choice for each chat either way.

To pick one, choose **Background** in the chat header, beside **Scene**. A panel opens with this chat's images and two buttons:

- Choose one of the thumbnails. It shows the newest images from this chat. Pictures drawn as **The place** are tagged **Place**, and the current background is ringed.
- **Upload an image** adds one of your own.
- **No background** takes it away.

To use a picture you drew, open its **Picture options** menu and choose **Use as background** (see [The picture menu](Pictures#the-picture-menu)). **The place** draws surroundings with nobody in them, which suits a stage best. The panel's empty state says the same.

<!-- image: desk-stage-group.webp (alt: "The Sprite look with a background behind the cast"). Not uploaded to the public repo yet; once it is, embed it here with a raw.githubusercontent.com link, as Home does. -->

The background is the chat's own background in SillyTavern's terms, so `/lockbg`, `/unlockbg` and `/bg` work on it, and stock SillyTavern shows it too.

### Faces that follow the story

When a character's reply has finished, Kotatsu reads it and picks a feeling for it. It does this with SillyTavern's local classifier, on your computer, with no request to your chat model. The feeling is saved on the message, so each swipe keeps its own.

- Every message in the Sprite look shows that message's face beside it, so the history stays readable while the stage shows the latest one.
- Only characters with a sprite set are read. Without sprites, nothing is classified.
- The first time it is needed, the classifier downloads its model. Offline and without the model, messages stay unlabelled and the card's art shows.
- A set that grows later improves old messages too, without reading them again.
- The face comes from how the reply ends, since that is where the character is now. In a long reply whose ending is unclear, Kotatsu also reads how it starts and uses the clearer of the two: a reply that opens furious and closes on a calm line of narration shows anger.
- When the classifier is not sure, the face rests on **neutral**.
- The classifier understands English. In other languages it is rarely sure, so the face mostly stays on neutral, unless Kotatsu translates first.
- **Chatting in another language:** in Settings → Extensions, under Character Expressions, tick **Translate text to English before classification**. Kotatsu then sends the few lines it reads from each reply to the provider picked under **Chat Translation** (Google unless you change it) and reads the English. It is off until you tick it. Open the chat again and the latest reply is read afresh. If the translator fails, replies are read as written until you open the chat again.
- SillyTavern's own **Character Expressions** extension is not needed for any of this and can stay off. The translate box above is the only one of its settings the Sprite look follows. If it is on, its sprite is hidden while the Sprite look is active, so there is one figure on screen; in the other looks it shows as it does in SillyTavern.

Your own messages, narration and pictures light nobody.

### Bust or full body

A full-body sprite is shown from the knees up, so everyone shares one floor line. A bust is shown whole. Kotatsu tells them apart by the picture itself: a figure that runs off the bottom of its canvas is a bust.

When a card has both sets, the stage picks one per character: the bust in a one-on-one chat or a two-character scene, the full body when three or more fill the sides. To always show one, set **Framing on stage** in [Card Studio](#sprites-in-card-studio) to **Bust** or **Full body**. **Auto** lets the stage choose.

### On a phone

On a phone, or any window 600 pixels wide or narrower, the Sprite look becomes a visual novel.

- **The scene.** The chat's background fills the screen (see [A background](#a-background)), with one big figure in the middle. It is the character who is speaking, else whoever replied last, else the first in the scene, in the face that fits the latest message.
- **The text box.** The latest message sits at the bottom, under its name tab. The box takes about a quarter of the screen, so the figure stays in view. A long message starts at its first sentence. When more waits below, the foot of the box fades and a small arrow shows.
- **Turning the page.** Tap the text to move to the next part of the message. A line is never cut in half or skipped. On the last part, a tap shows the message's details instead. You can also scroll the box with a finger.
- **The details.** Tap the name tab, on any part, to show the message's details: edit, copy and the cache readout. Links, buttons and a text selection keep their own taps.
- **History.** The **History** chip in the chat header lets the whole transcript back over the scene, with the figure stepping back. The chip then says **Scene**. Choose it to put the transcript away. Sending a message or changing chats also returns to the scene.
- **Switching backgrounds.** The **Background** chip is in the header too, as an icon on a phone.

<!-- image: phone-vn-rin-page1.webp (alt: "The Sprite look on a phone: one figure, the chat's background and the latest message in a text box"), phone-vn-history.webp (alt: "History over the scene"). Not uploaded to the public repo yet. -->

The faces beside each message and the speaker's small card are gone on a phone, because the figure is the face. A phone held sideways has room for the side stage, so landscape keeps the stage described above.

On a desktop window too narrow for a figure beside the column, the stage steps aside. In a scene, the **On stage** strip shows the cast.

## Sprites in Card Studio

A card's sprites live in **Card Studio**. Choose **Edit card** (the pencil) on a card in the library. The third chapter is named after the character, such as **How Hana looks**. It holds the sprites, along with the card's picture look. Card Studio has a **Simple** and an **Advanced** view, switched at the top. See [Card Studio](Card-Studio) for the whole page.

Sprites work on a card that already exists. A card you are still creating says that the character's faces can be added once the card is created.

Both views show a **Bust** and a **Full body** switch, each with a count of the faces it holds.

**Simple** is for looking and for filling gaps:

- Large tiles, a few feelings at a time, the bust set first. Use the arrows to turn the page.
- A row of chips for the main nine feelings. Choose a chip to jump to that feeling.
- An empty tile says what the stage shows instead, such as "Shows joy for now", and has an **Add** button for one picture.
- **Draw the missing 3…** (the number is how many of the main nine you lack), or **Draw a new set…** when none are missing. Both open [Generate a set](#generate-a-set).
- **Add pictures…** takes several files at once.
- **Touch-up…** opens [Touch-up](#touch-up), on the feeling you picked.

**Advanced** shows all 28 feelings in a dense grid, with:

- **Generate…**, **Add pictures…**, **Import a pack (.zip)** and **Touch-up…** (plus **Touch-up bust…** when the card has a bust set).
- **Framing**, with a live preview.

Next to the chapters, the card's hero shows the character. It has a **Sprite** and **Card art** switch, arrows to flip through the feelings, and **Fix holes**, which opens Touch-up on the sprite you are looking at.

### Bringing your own set

- **Upload** on an empty tile in Advanced, or **Replace** on a filled one, takes one PNG, WebP or GIF for that feeling. **Delete** removes it. In Simple, **Add** does the same for an empty tile.
- **Add pictures…** takes several files at once. A file named after a feeling goes to that slot: `joy.png` goes to joy. A file with any other name is skipped and listed, never guessed.
- **Import a pack (.zip)**, in Advanced, takes a ZIP of `<feeling>.png` files, SillyTavern's own pack format. A picture for a feeling the set already has replaces it.

These go into the set you have on show: the full-body folder `characters\<name>\`, or the bust folder `characters\<name>\bust\`. [Generate a set](#generate-a-set) makes both at once.

### Pixel checks

Kotatsu checks every sprite it shows and writes what it finds under the tile (in Advanced, a warning mark you can hover):

- **No transparent background: the stage will show a box.**
- **Touches the top edge: hair or head may be cut.**
- **Touches a side edge.** A bust is not checked for this, because a bust's shoulders meet the sides on purpose.
- **Small**, followed by its size: **may look soft on the stage**.

A warning does not stop anything. It tells you where to look. [Touch-up](#touch-up) fixes leftover background.

### Framing

Characters drawn by different hands rarely stand at the same size. **Framing** sets this character's place on the stage. It is in the Advanced view of Card Studio:

- **Height on stage**: their size against the rest of the cast.
- **Vertical position**: up or down on the stage.
- **Face position**: where the face sits in the sprite, for the face chips beside messages and on the bench.
- **Face zoom**: how close the face chips crop.
- **Framing on stage**: **Auto**, **Bust** or **Full body**, for a card with both sets.

The preview beside the knobs shows the figure the way the stage draws it, and a face chip. Changes save on their own. **Reset** puts the four knobs back and keeps **Framing on stage**. The framing is saved in the card file, so it travels when you share the card.

## Generate a set

Generate draws a whole set from one drawing: a neutral face and five feelings, each in both framings, cut out on a transparent background. Every picture is the same drawing with a new face painted in, so the outfit, hair and pose never drift between expressions.

In Card Studio's [looks chapter](#sprites-in-card-studio), choose **Generate…** (Advanced) or **Draw the missing…** / **Draw a new set…** (Simple). The **Generate sprites** sheet opens over Card Studio and walks through **Start**, **Masters**, **Masks**, **Expressions** and **Review**, with a **Face** step between Masters and Masks when it is needed.

### What you need

- **ComfyUI, on your own computer.** Set it up first under Settings → Pictures (see [Local ComfyUI](Pictures#local-comfyui)). An OpenAI or Gemini key draws pictures, but not a sprite set. If ComfyUI is not answering when you open Generate, the Start step says so and offers **Set up ComfyUI** (which closes Card Studio and opens Settings on Pictures) and **Check again**.
- **The engine's files.** When you choose **Draw masters**, Kotatsu checks your ComfyUI first. If something is missing, Generate lists **What this engine needs**, file by file, each marked **found**, **missing: needed** or **not installed (optional)**. Use that list: it names the exact files for the engine you picked. The Anima engines need, among others, a recent ComfyUI with the `AnimaLLLiteApply` node and an inpainting model in ComfyUI's `models\model_patches` folder.
- **A face detector, if you like.** With the Impact Pack's `UltralyticsDetectorProvider` node and its `face_yolov8m.pt` model, Kotatsu finds the face on its own. Without one, Generate adds a **Face** step where you drag a box around the face. Either way works.
- **A look for the card.** Generate starts from the card's Pictures look (see [LoRAs](Pictures#loras) for the **Look** group). A card with no look says "Type who they are first".

### The engines

| Engine | What it is for |
|---|---|
| **Anima base** | The default. The most expressive faces, and the eyes stay crisp through every repaint. |
| **Anima turbo** | The fast lane, with fewer steps per drawing, and it runs on smaller GPUs too. Its background colour wanders more from seed to seed, so draw more masters. Checked against v0.7.0: in one test run, 3 of 7 turbo masters passed the background check. |
| **Kroma** | A softer, pastel alternative from the KREA 2 family. Write colours into the tags, such as `red fox ears`. |

The Anima models are released by CircleStone Labs for **non-commercial use** under their own licence. Read the terms on the [Anima model page](https://huggingface.co/circlestone-labs/Anima) before you use them.

### Start

1. Pick an **Engine**.
2. Check **Who they are and what they wear**. It starts from the card's **Always include** tags. Write the character and their outfit as tags; the framing and background words are added for you. Changes here are for this set only; the card keeps its look.

   You can give the character a resting face here, such as `grin, confident` for a cocky captain. Kotatsu keeps it on the master and on the **neutral** face only. For every other feeling it leaves those words out, so sadness does not come out as a smirk with one tear. Only whole face words are left out (smile, grin, smirk, frown, blush, a mood such as `smug`, and the like). Traits such as `fangs` or `tear-shaped earrings` stay.
3. **Leave out** starts from the card's **Never include**. Anima turbo and Kroma ignore it.
4. The card's **LoRAs** show as chips. Their trigger words go into every drawing. To change them, edit the card's look.
5. Set **Masters to draw**, then choose **Draw masters**.

### Masters

A master is a full-body drawing on a lime background. Each one is cut out and checked, and shows a badge:

- **clean**: the cut came out clean.
- A warning in words: **white background, not the key colour**, **background colour too dull**, **background not flat**, **figure runs off the top or a side**, or **stray marks or text**.

A warning is not an error. It names what to look at. Draw more with **Draw 2 more**, or pick a master with a warning anyway if it looks right to you.

Click the master you want and choose **Use this master**. To start from your own drawing instead, choose **Use my own…** and pick a PNG.

Kotatsu then cuts a bust from the master and redraws it at a larger size.

### Face

This step only appears when your ComfyUI has no face detector, or the detector could not find the face. Drag a box on the master from the top of the head, bangs and crown included, to a little below the chin. Then choose **Use this face box**. The masks in the next step are placed from it.

### Masks

The bust shows with a coloured mask over the face. Anything painted is redrawn for each expression; the rest of the picture stays exactly as it is.

- **Mask**: **Features** covers the eyes, brows and mouth, for most feelings. **Flush** adds the cheeks, for blushes and embarrassment. When the look gives the character a resting face, sadness, anger and surprise start on **Flush** too, because the smaller mask tends to keep the resting mouth. You can change any of them.
- **Tool**: **Brush** paints more of the mask, **Eraser** takes it away, and **Size** sets the brush. **Reset masks** goes back to the proposed ones.
- **Mark**: click a mole, scar or tattoo to keep it pixel-exact on every expression. Click it again to remove it. **Clear marks** removes them all.
- **Expressions**: joy, anger, surprise, embarrassment and sadness, each with a tick, a **mild** or **strong** choice, and its mask. Untick one to leave it out.

Choose **Paint the expressions**.

### Expressions and review

The neutral face is painted first, then each feeling in turn, and each one appears as it finishes. **Cancel** stops the run.

When a drawing is cut out, the eyes, brows and mouth are protected. A bright highlight in an iris that happens to match the background colour stays in the eye instead of being cut out as a hole.

When all are done, **Review** shows both framings of every expression side by side, cut out on the stage colour. For any feeling except neutral:

- **New seed** paints it again.
- **Try mild** or **Try strong** paints it again at the other strength.

### Save

Choose **Save onto the card**. The full body goes into `characters\<name>\` and the bust into `characters\<name>\bust\`. A sprite with the same name is replaced. The stage switches to the new set without a reload.

After saving, **Touch-up full body…** and **Touch-up bust…** open [Touch-up](#touch-up) on either set, **Save again** saves after a reroll, and **New set** starts over.

### Closing and coming back

- Closing the sheet never stops a run. Open **Generate…** on the same card again and it reconnects to where the run is.
- **Discard**, then **Discard this run?**, drops a run you no longer want. The run's working files stay in the character's pictures folder.
- If Kotatsu restarts in the middle of a step, the run says it stopped. Choose **Start over** to draw a new set.

## Touch-up

Touch-up fixes what the background cut missed, by hand, across a whole set. Open it with **Touch-up…** (or **Touch-up bust…**) in the looks chapter of Card Studio, or from Review after saving. **Fix holes** on the card's hero opens it on one sprite.

The sprites of the set are listed on the left. Touch-up edits PNG files; other images are listed as "Not editable here (not PNG)".

### Tools

| Tool | Key | What it does |
|---|---|---|
| **Wand** | W | Click a leftover chunk of background. It clears that pocket only and softens the edge. **Shift**-click takes every visible background-coloured pixel. It also takes a shadow the model painted on the background under the feet, even in a colour of its own: click the shadow, and it goes with its edge. A patch inside the art, or one larger than a floor shadow, is left alone; erase those with **Shift** and the lasso. |
| **Lasso** | L | Draw around an area. Only background-coloured pixels inside go; the art stays. With **Alt** it restores inside; with **Shift** it erases everything inside. |
| **Smart brush** | B | Paint over an area. Only background-coloured pixels under it go. |
| **Restore** | R | Paints the original drawing back. |
| **Erase** | E | Clears anything you paint. |
| **Pan** | H | Moves the view. Space-drag pans with any tool. |

**Brush** sets the brush size (also **[** and **]**). **Tolerance** sets how close to the background colour a pixel must be to count. **Background** shows the colour Kotatsu takes as background.

### Seeing what is left

- The backdrop buttons show the sprite on a checkerboard, navy, black, white, magenta or a colour you pick.
- **Suspects** (S) marks pixels still showing whose original colour is the background colour. It points; you judge. On a white background it also marks eye whites and shine.
- **Alpha** (M) shows the transparency alone.
- **Compare to raw** (hold C) shows the original drawing.
- **Fit** (F) and **100%** (1) set the zoom. The mouse wheel zooms too, and **Up** and **Down** change sprite.

### Apply to matching and Sync body

A generated set is one drawing with different faces, so a fix on one sprite usually belongs on all of them.

- **Apply to matching sprites** (A) is on by default. Each edit also lands on every other sprite whose drawing is identical where you edited. A sprite in a different pose is skipped and named.
- **Sync body to matching sprites** copies this sprite's edges onto the others wherever their drawings are the same picture. Each face keeps its own. Use it when hair seems to shimmer as the face changes on stage.
- **Undo** (Ctrl Z) and **Redo** (Ctrl Y) reach every sprite an edit landed on.

**Keep figure** (K) drops loose specks and keeps the figure. **Revert** goes back to the sprite as it was loaded; **Undo** brings your edits back.

### Saving

**Save** (Ctrl S) saves the sprite you are on, and **Save all** (Ctrl Shift S) saves every edited one. The first time a sprite is saved, its original is kept once in a `.kotatsu\touchup-original` folder inside the set's folder. If you close with unsaved edits, Touch-up asks: **Save all and close**, **Discard**, or **Keep editing**.

### Sets you brought yourself

A generated set keeps each sprite's original drawing beside it, and most tools compare against that drawing. An uploaded set or pack has no original, so only **Erase**, **Lasso** (which erases), **Undo** and **Save** work on it. Touch-up says so when you open such a set.

## Good to know

- The Sprite look is part of Kotatsu's own layout. It does not show under the classic layout.
- The stage shows only characters that have a sprite set. In a scene, a character without one stays off the stage, and their messages keep the card's art.
- The narrator never takes a place on the stage.
- Sprite sets live in SillyTavern's own sprite folders, so other SillyTavern tools that read sprites see the full-body set as usual. The bust set sits in a subfolder beside it.
- A generated set's working files stay in the character's pictures folder, under `.kotatsu\sprite-runs`.
