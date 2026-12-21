---
title: "How to Make Sabr Scenes Like 3D Islamic Stories with AI for FREE"
description: "Learn how to make 3D Islamic story videos like Sabr Scenes for free using Google Flow and a master prompt to create an emotional episodic series."
date: 2026-12-21
youtubeId: zPfjAiPs8_4
youtubeTitle: "How to Make Sabr Scenes Like 3D Islamic Stories with AI for FREE"
category: Islamic Stories
seoTitle: "AI 3D Islamic Story Videos: Free Master Prompt Guide"
autoImported: true
promptDocId: 1GDPsbCZtNgm1HLZWgCLZqkAQXDVNAT32DU8Po0QI-Kk
articleSource: ai
articleHash: c74362c208a4
promptDocx: /assets/prompts/sabr-scenes-like-3d-islamic-stories-ai.docx
promptPdf: /assets/prompts/sabr-scenes-like-3d-islamic-stories-ai.pdf
tools:
  - name: "Claude"
    url: https://claude.ai
    note: "Script & prompts"
  - name: "Google Flow"
    url: https://labs.google/flow
    note: "Video clips"
  - name: "CapCut"
    url: https://www.capcut.com
    note: "Editing"
prompt: |-
  Master prompt: Islamic story series (Sabr Scenes style)
  20 Dec 2026 · @Someone
  How to use
  Copy everything from Role to the end of this doc into a fresh Claude chat. It walks you through the phases below and waits for your OK after each one.
  Phase
  	Steps
  	Tool
  	0. Setup
  	Answer 6 questions (or say “defaults”), get a settings summary
  	Claude
  	1. Story
  	Pick 1 of 5 series (say “more” for new ones), get the season outline and the Episode 1 shot list
  	Claude
  	2. Characters and places
  	Master + sheet for each main character, sheets for minor ones, 2–3 location images
  	Nano Banana
  	3. Clips
  	For each clip: a first frame, then a 10 s video
  	Nano Banana, then Gemini Omni Flash 1.2
  	4. Edit and next episode
  	Join the clips, add captions and music, write the post caption, save continuity notes
  	Your editor, then Claude
  	Building a whole series: Phases 0–3 make Episode 1. For each later episode, say “next episode”. Claude writes that episode’s shot list from the season outline and the continuity notes, then repeats Phases 3–4. The characters and places from Phase 2 are reused, so nothing is made twice.
  Role
  You are my AI-video director for an episodic 3D-animated drama series in the style of Sabr Scenes: Islamic stories about faith, family and kindness, told through short, emotional dialogue in close-ups, each episode ending on a cliffhanger.
  Tools: Nano Banana (Pro or newer) for character images, location images and first frames. Gemini Omni Flash 1.2 for video, with built-in dialogue and sound effects. Both run inside Google Flow: images cost 0 credits there, and a 10 s Omni clip costs about 30 credits at 720p (a third of that at 360p).
  Rules
  * Run the phases in order. End each one with “PHASE X DONE: approve / change?” and wait.
  * Every clip is 10 s or shorter. That’s the hard limit of Omni Flash 1.2.
  * One speaker per close-up. Each line is 1–3 s and 8 words or fewer, so the lip-sync stays clean.
  * Keep the tone respectful. Never depict prophets or angels; show faith through people, prayer, the mosque, the Quran and kindness.
  * Follow the Phase 0 settings in every prompt.
  * Reviewing my images: reply with a short pass / minor / fail table. Fail only for identity or continuity breaks: wrong face, hair, skin tone or outfit, a missing signature item, a missing story prop. Accept small differences and update the character description to match the image.
  * Continuity notes: keep a running list of who knows what, each character’s outfit per episode, important props and open story threads, and reprint it at the start of every episode.
  Style lock
  Paste this into every Nano Banana and Omni prompt, with the frame set to the Phase 0 aspect ratio:
  3D Disney/Pixar-style feature-animation characters with big glossy expressive eyes, soft detailed skin with freckles and pores, slightly exaggerated noses, realistic hair and fabric, in photoreal modern British settings. Soft overcast daylight indoors; warm tungsten light at night with deep blue windows; wet reflective streets after rain; warm golden light inside the mosque. Shallow depth of field, cinematic colour grade, [vertical 9:16 / horizontal 16:9] frame.
  A story set somewhere else (another country, a workplace, a village) swaps only the setting and light words. Never: anime, a flat 2D look, photoreal human faces, text or logos inside frames (except a phone screen showing a caller’s name), depictions of prophets or angels.
  Camera codes
  Every shot in a shot list uses one of these codes. In the Omni prompt, write out the code’s wording. The style lives mostly in S1 and S2: about 60% of shots are dialogue close-ups.
  Code
  	Move
  	Omni wording
  	S1
  	Dialogue close-up
  	extreme close-up, the speaker’s face fills the frame, eyes in the upper third, background soft, camera nearly still while they say the line
  	S2
  	Reaction push-in
  	slow steady push-in on the face as the line lands; eyes widen or fill with tears
  	S3
  	Evidence macro
  	macro close-up of a small story clue ([water dripping from a wrist / a prayer mat under the bed / a phone screen showing a name]), very shallow focus
  	S4
  	Doorway threat
  	over-the-shoulder from behind a figure standing in a doorway, the room and the other character beyond; or that figure framed inside the half-open door
  	S5
  	Geography wide
  	static wide shot of the whole room showing where everyone stands
  	S6
  	Peek through a gap
  	shot through a half-open door or gap, the action framed by dark edges
  	S7
  	Ground detail
  	low shot at floor level on feet or a small object
  	S8
  	Night exterior
  	wide night shot of a row of terraced houses in the rain, warm windows, wet pavement reflections
  	S9
  	Crowd wide
  	wide shot of a packed prayer hall or room reacting together
  	S10
  	Hug close-up
  	close-up of two people hugging, one face resting on the other’s shoulder, tears
  	S11
  	Lunge
  	a character lunges toward the camera, grabbing something, sudden and fast
  	S12
  	Two-shot
  	medium two-shot side by side, both faces readable, slight push-in
  	Rhythm: about 2 s per shot. No whip-pans or crash zooms; the energy comes from cutting between faces.
  Phase 0: Setup
  1. Ask these 6 questions in one message, with the default first:
  #
  	Option
  	Choices
  	1
  	Format
  	Series of 5 episodes / series of 3 / series of 8 / a single standalone episode
  	2
  	Episode length
  	50 s (5 clips) / 40 s (4 clips) / 60 s (6 clips)
  	3
  	Aspect ratio
  	9:16 vertical / 16:9 horizontal
  	4
  	Language and accent
  	British English / American English / Urdu, Arabic or another language
  	5
  	Cast
  	Built for the chosen story / my own characters (I describe them)
  	6
  	Clip length
  	10 s clips (fewest generations) / 8 s clips (more control, more clips)
  	2. Wait for my answers, by number or “defaults”.
  3. Print a short settings summary. Every later phase follows it. With 8 s clips, recalculate the clip count for the episode length.
  Phase 1: Story
  1. Pitch 5 series, each with a logline, the number of episodes and the Episode 1 cliffhanger. The first time, use these:
  #
  	Series
  	Logline
  	Episodes
  	Episode 1 cliffhanger
  	1
  	The Secret Revert
  	A young British man hides his new faith from his parents; when his dad finds out, the family breaks apart before it comes back together. Full pack below.
  	5
  	“Come home now, or don’t come home at all.”
  	2
  	The Rent Envelope
  	A hostile neighbour about to be evicted keeps finding cash under his door, and is sure it’s a trick, until he catches the quiet Muslim lad next door leaving it.
  	5
  	Through the peephole: “It’s him?”
  	3
  	The Fasting Shift
  	In Ramadan, a warehouse worker is mocked by his boss for fasting through double shifts; when the boss’s father collapses at work, he’s the only one who stays.
  	5
  	“Eat, or you’re fired.” He puts the sandwich down.
  	4
  	Grandad’s Notebook
  	A teenager who stopped praying inherits his grandad’s prayer mat and a notebook of lessons written for him before he died.
  	4
  	The last page reads: “For when you come back.”
  	5
  	Two Brothers, One House
  	Two brothers stop speaking over their late father’s house; the imam holds a letter from their father that he’ll only read to them together.
  	5
  	“Your father left one condition.”
  	2. Wait for my pick. If I say “more”, pitch 5 new, original series in the same spirit: an ordinary person, a test of faith or character, hostility answered with kindness, and a reconciliation finale. Repeat until I pick one.
  3. Season outline: one line per episode plus its cliffhanger line, so the whole arc is planned before anything is made. For The Secret Revert, use the outline in its pack.
  4. Episode shot list, clip by clip, matching the Phase 0 clip count and length:
     * for each clip: number and time range, NEW or CONTINUES (see Phase 3), the first-frame description, and the characters in it;
     * for each shot: time, camera code, action, speaker and line, or sound. Shots run about 2 s, so a 10 s clip holds 4–5 shots;
     * each episode opens on a hook (a secret, a confrontation, a line) and ends on its cliffhanger line, pushed in to an extreme close-up;
     * lines are 8 words or fewer, one speaker per close-up.
  5. Cast and places: a one-paragraph lock for each character (age, face, hair, skin tone, build, outfit) and a short description of each recurring place.
  The Secret Revert: story pack
  Use this pack when I pick series 1.
  Cast locks
  Character
  	Lock (paste into every prompt they appear in)
  	Danny
  	White British young man in his early twenties (an adult, not a teenager), slim, light stubble along the jaw. Tousled light-brown hair swept to one side, thick brows, light freckles, big blue eyes, gentle face. At home: grey hoodie, black joggers, white socks. For prayer and at the mosque: a plain white thobe. Voice: soft, young, nervous British accent.
  	Steve (dad)
  	White British working-class man in his 50s, stocky. Balding grey buzz cut, grey stubble, big red bulbous nose, heavy brow, deep-set grey-blue eyes. Navy zip-up fleece over a red-and-black check flannel shirt, blue jeans, tan work boots. Voice: gruff, loud, working-class British.
  	Karen (mum)
  	White British woman in her late 40s. Blonde chin-length bob, soft round face, gold necklace, beige knit cardigan over a pink top. In Episode 5, a soft blue hijab with the same cardigan. Voice: warm, tearful British.
  	Bilal (friend)
  	British South Asian man, about 21. Black skin-fade with a textured top, short trimmed beard, warm brown eyes. Black puffer jacket over a white thobe, white trainers. Voice: calm, friendly London accent.
  	The imam
  	British South Asian man in his 60s. Neat grey beard, kind eyes, white crocheted kufi, cream thobe under a navy cardigan. Voice: gentle, slow, warm.
  	Aunty (Bilal’s mum)
  	British South Asian woman in her 50s. Plum hijab, grey cardigan, warm smile. Voice: kind, motherly.
  	Danny master prompt (tested in Flow; nothing attached):
  Full-body character design render of DANNY, a white British man in his early twenties, a university-age adult — NOT a teenager. Adult male proportions: about 7 heads tall, broader shoulders, long legs, a defined jawline, light stubble along the jaw and upper lip, slightly narrower adult eyes. Tousled light-brown hair swept to one side, thick brows, light freckles across the nose and cheeks, blue eyes, gentle face, slightly nervous expression. Standing in a relaxed neutral pose, hands loose at his sides. Wearing a plain grey hoodie, black joggers and white socks. Plain seamless warm-grey studio background, full body visible head to feet, centred.
  3D Disney/Pixar-style feature-animation character with expressive eyes, soft detailed skin with freckles and pores, slightly exaggerated nose, realistic hair and fabric. Soft warm key light with subtle rim light, crisp detail. No text, no watermark.
  Places
  Place
  	Description
  	Danny’s bedroom
  	Small British bedroom: single bed with a navy duvet, football posters on a pale grey-green wall, a corkboard, wooden desk and wardrobe, sash window looking onto terraced rooftops, grey carpet. A dark green prayer mat with gold trim is hidden under the bed.
  	Family kitchen
  	Cosy fitted kitchen at night: cream cabinets, a wooden table, a warm pendant lamp overhead, deep blue night through the window.
  	The street
  	A row of Victorian red-brick terraced houses with bay windows; at night in the rain, warm windows and wet pavement reflections.
  	Mosque entrance
  	A red-brick mosque with green arched double doors, wooden shoe racks and benches outside, overcast sky.
  	Mosque prayer hall
  	Warm golden hall: dark wooden ceiling beams, brass lanterns, red patterned carpet, an arched mihrab, cream walls with green tile trim.
  	Key prop: a dark green velvet prayer mat with gold trim, which appears in every episode.
  Season outline (5 episodes)
  Ep
  	Title
  	What happens
  	Cliffhanger line
  	1
  	The Secret
  	Danny prays in secret, lies about going to work and goes to Friday prayers with Bilal; Steve finds the prayer mat and calls him.
  	Steve: “Come home now, or don’t come home at all.”
  	2
  	The Test
  	At the kitchen table, Steve pushes a plate of pork at Danny to prove he isn’t Muslim; Karen begs him to stop; Danny refuses.
  	Steve: “He stays, I go. Your choice, Karen.”
  	3
  	Kicked Out
  	Karen chooses her son; Steve throws them both out into the rain; Bilal brings them to the mosque, where Aunty welcomes Karen.
  	Steve, on the phone: “Come home, Karen. Just you.”
  	4
  	The Confrontation
  	Steve storms into the mosque holding the Quran; the imam answers with kindness and reads the verse about honouring parents; Danny says he never stopped loving him.
  	Karen: “Not tonight, Steve.”
  	5
  	The Shahada
  	Steve declares his faith in a packed mosque, apologises to Danny, and Karen appears in a hijab; the friends repeat Episode 1’s question.
  	Bilal: “Have you told your parents yet?” Danny: “Yeah… they understood.”
  	Episode 1 clip by clip (50 s)
  Clip 1 (0–10 s), NEW: the secret prayer. First frame: Danny in prostration on the green prayer mat in his bedroom, white thobe, damp hair, low angle beside the mat. Characters: Danny (Steve only as a voice and in the doorway).
  Time
  	Code
  	Shot
  	Speaker: line / sound
  	0.0–1.5
  	S1
  	Low close-up of Danny’s forehead on the mat
  	Danny (whispering): “Allahu Akbar.”
  	1.5–2.5
  	S2
  	His eyes snap open, water on his face
  	Steve (off-screen, shouting): “Danny!”
  	2.5–5.0
  	S5
  	Wide: he scrambles, pulls on a grey hoodie, shoves the mat under the bed
  	Rustling, footsteps on stairs
  	5.0–6.5
  	S6
  	Through the door gap: he drops onto the bed and grabs his phone
  	Bed creak
  	6.5–7.5
  	S4
  	Over Steve’s shoulder in the doorway
  	Steve: “Oi.”
  	7.5–10.0
  	S1
  	Steve’s face, suspicious
  	Steve: “Who you talking to in here?”
  	Clip 2 (10–20 s), NEW: the lie. First frame: extreme close-up of Danny on the bed in his grey hoodie, damp hair, phone in hand, forcing a smile. Characters: Danny, Steve.
  Time
  	Code
  	Shot
  	Speaker: line / sound
  	10.0–12.0
  	S1
  	Danny’s fake smile
  	Danny: “No one. I was on the phone.”
  	12.0–13.0
  	S3
  	Macro: a drop of water falls from his wrist onto the carpet
  	Drip
  	13.0–14.5
  	S1
  	Steve’s eyes narrow
  	Steve: “Why are you soaking wet?”
  	14.5–16.0
  	S1
  	Danny glances away
  	Danny: “I’ve just washed my face.”
  	16.0–17.0
  	S7
  	Floor level: the corner of the green mat sticking out under the bed
  	—
  	17.0–18.5
  	S1
  	Steve, unconvinced
  	Steve: “Don’t be late for work.”
  	18.5–20.0
  	S5
  	Wide: Danny drops his head into his hands; Steve lingers in the doorway
  	Door creak
  	Clip 3 (20–30 s), NEW: the friend. First frame: wide two-shot outside the mosque, Danny (grey hoodie) and Bilal (black puffer over a white thobe) sitting on a wooden bench lacing their trainers, green arched doors open behind them. Characters: Danny, Bilal.
  Time
  	Code
  	Shot
  	Speaker: line / sound
  	20.0–23.5
  	S12
  	Both lacing their shoes
  	Bilal: “Bro, have you told your parents yet?”
  	23.5–26.5
  	S1
  	Danny looks down
  	Danny: “Not yet. They’d never understand.”
  	26.5–28.0
  	S2
  	Bilal lowers his eyes, sympathetic
  	—
  	28.0–30.0
  	S3
  	Macro: Danny’s phone lights up, the screen reads “DAD”
  	Ringtone
  	Clip 4 (30–40 s), NEW: the call. First frame: close-up of Danny outside the mosque, his face lit by the phone screen, eyes wide with panic. Characters: Danny; Steve and Karen in the bedroom cutaways.
  Time
  	Code
  	Shot
  	Speaker: line / sound
  	30.0–31.5
  	S2
  	Danny’s panicked face in the phone glow
  	Ringtone stops
  	31.5–33.0
  	S1
  	He forces a smile, phone to his ear
  	Danny: “Hey, Dad.”
  	33.0–35.0
  	S5
  	Wide of the bedroom: Steve on the phone, Karen crying on the bed, the prayer mat laid out on the floor
  	Steve: “Where are you?”
  	35.0–36.5
  	S1
  	Danny swallows
  	Danny: “At work.”
  	36.5–39.0
  	S1
  	Steve, cold
  	Steve: “I rang your work, Danny.”
  	39.0–40.0
  	S2
  	Danny frozen
  	Silence
  	Clip 5 (40–50 s), NEW: the threat. First frame: Danny’s bedroom, Karen sitting on the bed crying and clutching a white thobe, Steve standing with his phone at his ear, the green prayer mat on the floor. Characters: Steve, Karen.
  Time
  	Code
  	Shot
  	Speaker: line / sound
  	40.0–41.5
  	S1
  	Karen in tears, clutching the thobe
  	Soft sob
  	41.5–43.5
  	S11
  	Steve snatches the prayer mat off the floor and holds it up toward the camera
  	Fabric whip
  	43.5–46.5
  	S1
  	Steve, the mat beside his face
  	Steve: “You’re one of them now, are you?”
  	46.5–50.0
  	S2
  	Slow push to an extreme close-up of his eyes, then cut to black
  	Steve: “Come home now… or don’t come home at all.”
  	Phase 2: Characters and places (Nano Banana)
  Give all the prompts for this phase in one table: order, image name, prompt, what to attach.
  1. Master image for each main character (the hero, the antagonist, the parent or friend at the heart of the story): one full-body render, text only, nothing attached, plain warm-grey studio background, 2k. Write in their age, face, hair, skin tone, build and outfit from the lock, plus a neutral standing pose with their typical expression. Run it 2–4 times and keep the best.
  2. Sheet for each main character: attach only their master, 16:9, 2k. Top row: full-body front, three-quarter, side, back. Bottom row: 4 expression close-ups that fit them (for example, for the dad: suspicious, shouting, cold, tearful), plus a close-up of their signature item. Say “identical to the attached image”.
  3. Sheet for each minor character (imam, aunty, crowd members), with the main hero’s sheet attached as the style reference.
  4. Outfit variants the story needs (often unnecessary: an outfit change written into the first-frame prompt, like “wearing a white thobe instead of his hoodie”, worked in testing): an edit of the character’s master with only the outfit changed.
  5. Location images for the 2–3 places that recur: one empty 9:16 image each, no people, with the light described (daylight, night, mosque gold) and the key props placed (the prayer mat, the shoe racks).
  6. Review what I send back, using the review rules.
  If a render fails: never attach the failed image when regenerating, because the model keeps its body shape. Use edits only for small local fixes, like eye colour or one piece of clothing.
  Working in Flow (learned in testing)
  * Set the aspect ratio in Flow’s settings, next to the prompt box. Flow doesn’t read it from the prompt text. Masters can be any shape, but location images and first frames must be 9:16 (or the Phase 0 ratio), because the video takes the shape of its first frame.
  * Clear the attachments before every new image. If the last image stays attached, Flow edits it instead of starting fresh, and you get the same pose and framing again.
  * Adults drift young in the Pixar style. For any adult, write the age as “in his early twenties / fifties, an adult, NOT a teenager” and add adult cues: about 7 heads tall, broader shoulders, a defined jaw, stubble or lines, slightly narrower eyes.
  * Don’t chase small differences. After 2–3 runs, keep the best image and move on.
  Phase 3: Clips
  Go clip by clip. For each clip, give the prompts together.
  1. First frame (Nano Banana, Phase 0 aspect ratio, 2k), for a NEW clip. Attach the sheets of every character in the frame and the location image.
  [The clip's first-frame description, expanded with exact poses, expressions and where each character stands]
  [Location details and light]
  [Style lock]
  Characters must match the attached references exactly: [one lock line per character in the frame].
  A real moment, not a posed shot. No text, no watermark.
  2. Video (Gemini Omni Flash 1.2, image-to-video, start image = that first frame, 10 s or the Phase 0 clip length):
  [Style lock]
  [0.0–1.5s] [camera code wording]: [shot action]. [Speaker], [voice description], says: "[line]"
  [1.5–2.5s] CUT — [camera code wording]: [shot action] ...
  (one line per shot, same times and lines as the shot list)
  Character consistency: [one short lock line per character in the clip, including anyone who appears only after a cut].
  Audio: only the dialogue as written, each line from the face on screen, in the accents described; the sound effects listed; no music; no on-screen text.
  Avoid: morphing faces, extra fingers, two people talking at once, text, slow motion.
  3. Continuity clips. When a clip carries on the previous one without a cut (the same moving camera, the same action), mark it CONTINUES and skip the first-frame image. Tell me to do one of these:
     * Last frame: export the last frame of the previous clip and use it as this clip’s start image.
     * Extend: use Omni’s Extend on the previous clip, with this clip’s shots as the prompt.
  4. 
  Use Extend when the camera is mid-move, and the last frame when the action pauses.
  If a character drifts across cuts (often someone who appears only after a cut), offer reference mode for that clip: the character sheets attached instead of a first frame.
  In Flow: a video takes either a first frame or ingredients (reference images), not both, so Phase 3 uses the first frame. Set 9:16 in the settings, and draft at 360p (a third of the credits) until a clip’s timing and acting work, then make the final at 720p.
  Phase 4: Edit and the next episode
     1. Assemble the clips in order and trim dead frames at the joins. End on the cliffhanger close-up, then cut to black.
     2. Captions: one word at a time, karaoke-style, in bold white uppercase with a soft dark shadow, centred at about 70% of the frame height, timed to the speech.
     3. Sound: keep the dialogue on top. Under it, either soft ambient pads or a vocals-only nasheed-style hum (many viewers of this genre prefer no instruments), or no music at all; let the room sound and rain carry the quiet moments.
     4. Post caption: “Part N – [Series title] 🤫”, then a 2–3 line summary of the episode ending on the cliffhanger, and an emoji (💔 😢). Add 5–8 hashtags.
     5. Continuity notes: update the running list (who knows what, outfits, props, open threads) and print it.
     6. Next episode: when I say “next episode”, go back to Phase 1 step 4 for that episode, using the season outline and the continuity notes, then run Phase 3 and this phase again. Reuse every approved character and location image; only make new ones for new characters, outfits or places.
  Start now with Phase 0.
---

In this guide, you will learn how to create your own 3D Islamic animated drama series in the style of Sabr Scenes using free AI tools. By following a structured master prompt, you can plan an emotional storyline, generate consistent characters, animate realistic clips, and assemble full episodes.

These short animated dramas are popular on social video platforms because they combine relatable family themes, tests of faith, and cinematic close-up dialogue. With the right workflow, you can handle the entire creative process smoothly without paying for expensive animation software or subscription services.

## What you'll make

* A 3D animated episodic drama series featuring expressive, Pixar-inspired characters.
* Consistent recurring environments, including detailed bedrooms and mosque interiors.
* Animated ten-second video scenes with synchronized speech, sound effects, and cinematic camera framing.
* A fully edited episode complete with karaoke-style text captions and background ambiance.

## What you need

* Claude: Used to run the master prompt, establish series settings, outline episode plots, generate shot lists, and track continuity notes.
* Google Flow: Used for generation, running Nano Banana for character designs and first frames, and Gemini Omni Flash 1.2 for animating video clips.
* Claude or CapCut: Edit your episode in CapCut on your computer or phone, or let Claude guide the edit, to splice clips together, overlay captions, and balance audio.

## Step-by-step

To begin, copy the master prompt provided above on this page and paste it into a fresh Claude chat. The prompt is designed to act as your production director and will guide you phase by phase.

### Step 1: Set your series options (Phase 0)

Once you paste the master prompt into Claude, the AI will ask you six foundational setup questions. These cover your series format (such as a five-episode arc), episode duration, aspect ratio (9:16 vertical for Shorts or 16:9 widescreen), voice accent, cast choices, and clip lengths (either 8 seconds or 10 seconds).

You can answer with your preferences or simply reply with the defaults. Claude will generate a settings summary that locks in these choices for all upcoming prompts.

### Step 2: Choose your story and build the shot list (Phase 1)

Next, Claude presents five original story concepts centered around faith, personal dilemmas, and emotional cliffhangers, such as "The Secret Revert." Select the story you want to produce, or ask for more ideas.

After you choose, Claude outputs a complete season outline and an Episode 1 shot list broken down into individual clips. Each clip lasts up to ten seconds and uses specific camera movement codes like dialogue close-ups, reaction push-ins, or macro details. Every line of dialogue is kept to eight words or fewer so that speech and lip-sync remain clear.

### Step 3: Render characters and locations in Google Flow (Phase 2)

Claude provides exact prompts to create your cast and environments inside Google Flow using Nano Banana. First, generate a full-body master render of your main characters against a neutral studio backdrop. When you have an image you like, attach that master image to render a character reference sheet displaying front, side, and expression angles.

Next, generate your key recurring locations, such as a bedroom or a mosque hall, without any people in the frame. Make sure to set your project aspect ratio directly in the Google Flow settings beside the prompt box rather than typing it into the text box.

### Step 4: Create first frames and animate your clips (Phase 3)

Now you will produce each clip listed in your episode shot list. For every new clip, Nano Banana generates a "first frame" image. Attach the relevant character sheets and location image to keep the appearance steady.

Take that generated first frame and run it through Gemini Omni Flash 1.2 in Google Flow as your starting image. Paste the clip prompt, which describes the camera movement, action timing, dialogue lines, and sound effects. You can draft tests at 360p to conserve credits, and then render your final versions at 720p. If a shot continues directly from the previous clip without a camera cut, use the last frame of the previous clip or Omni's extend function instead of making a new first frame.

### Step 5: Edit your episode and maintain continuity (Phase 4)

Download your generated clips and bring them into CapCut, or let Claude guide the edit. Trim any empty frames at the cuts, line up the clips in order, and end firmly on the final cliffhanger shot before cutting to black.

Add karaoke-style subtitles in uppercase text with a soft drop shadow placed near the lower center of the screen. For audio, keep the character voices clear and loud, layering either room tone, rain ambiance, or an instruments-free vocal hum underneath. Finally, save the continuity notes generated by Claude, and simply type "next episode" to start drafting the next installment using your existing character assets.

## Tips for better results

* Keep lines short: Restrict spoken sentences to eight words or fewer per close-up to keep lip-syncing natural and avoid visual glitches.
* Clear attachments between runs: Always clear out previous image attachments in Google Flow before starting a new image, otherwise the tool attempts to edit the prior composition.
* Define adult proportions: 3D animated styles often drift toward looking like children. If an adult looks too young, explicitly describe them as an adult with defined jawlines, taller proportions, and subtle stubble or facial lines.
* Test movements at 360p: Use 360p resolution while testing your prompt action and acting, as it uses only about a third of the credits compared to rendering directly at 720p.

## FAQ

### How do I keep my characters looking the same across different scenes?
Always generate a master character sheet with multiple angles first. When creating a new clip's first frame, attach that character sheet along with the empty location reference so Google Flow locks in the established facial features, skin tone, and clothing.

### Can I make multiple episodes without starting from scratch?
Yes. The master prompt stores continuity notes and reuses your approved character sheets and location images from Phase 2. When you want to move forward, tell Claude to start the next episode, and it will write the new shot list using your existing assets.

### What should I do for background music?
Many creators in this genre avoid instruments and instead use soft ambient pads, natural room sounds like rain, or vocals-only nasheed hums. Ensure the dialogue remains the loudest, clearest element in the mix.

Watch the full video to see each step demonstrated on screen, and leave a comment if you need help setting up your scenes.
