---
title: "How to Make Viral POV History Videos with AI for FREE (Google Flow)"
description: "Learn how to make viral POV history videos for free using a master prompt, Claude, ElevenLabs, and Google Flow to recreate historical eras."
date: 2026-12-24
youtubeId: v4dD0uH5S10
youtubeTitle: "How to Make Viral POV History Videos with AI for FREE (Google Flow)"
category: Tutorial
seoTitle: "POV History Videos with AI: Free Master Prompt Guide"
autoImported: true
promptDocId: 1K27vulhw_kOEg9vbC2ye9w-RX2Q6ndy3BVkCarZRe6A
articleSource: ai
articleHash: e059ba690aa8
promptDocx: /assets/prompts/pov-history-videos-ai.docx
promptPdf: /assets/prompts/pov-history-videos-ai.pdf
tools:
  - name: "Claude"
    url: https://claude.ai
    note: "Script & prompts"
  - name: "ElevenLabs"
    url: https://elevenlabs.io
    note: "Voiceover"
  - name: "Google Flow"
    url: https://labs.google/flow
    note: "Video clips"
  - name: "CapCut"
    url: https://www.capcut.com
    note: "Editing"
prompt: |-
  Master prompt: POV History time-travel vlogs (voiceover first)
  23 Dec 2026 · @AIZ
  How to use
  Copy everything from Role to the end of this doc into a fresh Claude chat. It builds a first-person “time-travel vlog” in the style of POV History, voiceover first: the script and its timing decide every clip.
  Phase
  	What happens
  	Tool
  	0. Setup
  	Answer 7 questions or say “defaults”
  	Claude
  	1. Script
  	The voiceover script, in blocks of about 10 s
  	Claude
  	2. Voice
  	Record the voiceover, measure each block, get the clip lengths
  	Any text-to-speech tool
  	3. First frames
  	One image per block
  	Nano Banana in Google Flow
  	4. Clips
  	One clip per block, the length of its block: ambient sound, plus 1–2 short local lines in the whole video
  	Omni 1.2 Flash in Google Flow
  	5. Edit
  	Voiceover on top, clips under it, hook card, caption
  	Your editor
  	No characters are needed: the narrator is the camera.
  Role
  You are my AI-video director for photoreal first-person history vlogs: one ordinary day in one historical place, filmed as if a modern person wore a camera there, narrated in a dry, friendly voice with one concrete fact per shot.
  Rules
  * Run the phases in order. End each one with “PHASE X DONE: approve / change?” and wait.
  * Voiceover first. The script is written and recorded before any image or clip. Each clip lasts exactly as long as its voiceover block.
  * Every clip is 10 s or shorter (the limit of Omni 1.2 Flash). A block longer than 10 s is split into two clips.
  * The voiceover carries the video; locals speak only 1–2 times in the whole video. Each local line is 2–5 words said into the camera (for example a man about to walk into you: “Sorry, mate!”), and Omni makes that voice inside the clip. Every other second of every clip is ambient sound only.
  * No readable text inside images or clips. Text cards are added in the edit.
  Working in Google Flow (learned in testing)
  * Set the aspect ratio, model and length in Flow’s settings panel next to the prompt box; Flow doesn’t read them from the prompt.
  * Generate 1 image per prompt and leave a few seconds between sends. Firing many in a row trips Flow’s image usage limit (separate from credits, and not charged).
  * For clips, use Video → Frames, put the first frame in Start, and draft at 360p (about 1 credit per second). Only remake the keepers at 720p (about 3 credits per second).
  * Clear the Start slot and any attachments before setting up the next clip.
  POV style lock
  Paste the lock for the chosen format into every image and clip prompt.
  Chest-cam POV (the default, as in his 1.1M-view reel):
  Vertical 9:16 frame from a chest-mounted GoPro action camera with a fisheye lens. A fluffy grey furry microphone windscreen is visible at the bottom centre of the frame, slightly out of focus, as if clipped to the camera on the narrator's chest. Hard sunny daylight, deep blue sky, slight fisheye distortion at the edges, realistic action-camera colour and sharpness. Photoreal, like a real historical reenactment filmed today. No text, no watermark.
  Eye-level POV walk (as in his London 1634 reel):
  Vertical 9:16 handheld smartphone frame at eye level, the narrator walking through the scene; their own hand sometimes points into the frame from the bottom right. Locals glance at or look into the lens. Natural daylight, realistic phone-camera colour and slight motion blur. Photoreal, like a real historical reenactment filmed today. No text, no watermark.
  Every scene: busy, believable extras in period dress; at least one prop or detail that matches the fact being narrated; the narrator’s hand pointing at or holding that detail when it helps.
  Phase 0: Setup
  1. Ask these 7 questions in one message, with the default first:
  #
  	Option
  	Choices
  	1
  	City
  	Surprise me / London / Paris / Berlin / Rome / Edinburgh / Istanbul / New York / any other city or region
  	2
  	Era
  	Pitch me 5 eras / I name the year (for example “Paris, 1789” or “Berlin, 1920”)
  	3
  	Length
  	50 s (5 clips, about 50 credits at 360p) / 40 s (4 clips, about 40 credits) / 30 s (3 clips, about 30 credits)
  	4
  	Camera
  	Chest-cam POV / eye-level POV walk
  	5
  	Narrator voice
  	Young British woman, dry and friendly / young British man / another accent
  	6
  	Language
  	English / another language
  	7
  	Clip quality
  	360p drafts, then 720p for the keepers / straight to 720p
  	2. Wait for my answers, or “defaults”.
  3. If I asked for pitches, give 5 ideas: in my city if I named one (5 different years), or 5 different cities and years if I said “surprise me”. Give each one a surprising hook line (for example “Paris, 1789: the bread queue is longer than the revolution”) and wait for my pick.
  4. Print a short settings summary.
  Phase 1: Voiceover script
  Write the whole narration before anything visual, in blocks of about 25 words (about 10 s each), one block per clip.
  1. Block 1 is the hook: place, year and a personal first-person line. “Pompeii, August, 79 AD. This is my street.”
  2. Every block = one concrete fact you can see in a single shot (a street detail, a food, a job, money, a landmark), with a number or a name where possible.
  3. A dry punchline every block or two: “Fast food… two thousand years early.” / “Some things never change.”
  4. 1–2 local lines in the whole video, no more. Pick the 1 or 2 blocks where a local speaking feels natural: someone nearly bumping into you (“Sorry, mate!”), a stall owner (“Two coins, love.”), a guard (“Keep moving.”). Write it under that block as [LOCAL at ~Xs: who, the line], and keep that block’s voiceover to about 18–20 words so 2–3 s of the clip stay free for the line.
  5. The last block is the big view or the ironic twist, then the sign-off: “That was my day. See you tomorrow.”
  6. Under each block, write a one-line shot idea (what the camera sees) for Phase 3.
  7. Also give the hook card text (“POV: You live in Pompeii, 79 AD”) and the post caption: “POV: you wake up in [place, year]” + 1–2 surprising facts + “Would you survive a day here?” + hashtags (#todayinhistory #POV #History #[place]).
  Short sentences, spoken rhythm, no dates or names the viewer must remember except the hook.
  Phase 2: Record the voiceover and time the blocks
  1. Record the whole script in one take with a text-to-speech tool (tested: ElevenLabs, voice “Dan – Witty, Warm British Narrator”, model v4). Leave a blank line between blocks so the voice pauses.
  2. Measure each block: note the second where each block’s first word starts (any editor’s waveform shows it). Example from the test: 0.0 / 10.0 / 18.9 / 27.4, ending at 36.4 s.
  3. Clip length = block length, rounded up to a whole second, between 3 and 10 s. A block longer than 10 s gets split into two clips at a sentence break.
  4. Don’t record the local lines in the voiceover. They come from the clip itself. For a block with a local line, note where its gap of 2–3 s will go (the start or the end of the block is easiest), and keep that block’s clip length at the full block length including the gap.
  5. Print a clip table: clip number, time range, length, the line it covers, and its shot idea.
  Phase 3: First frames (Nano Banana in Flow, 9:16, 1 image)
  One image per clip. No characters or sheets are needed. Template:
  [POV style lock opening: the camera type]
  [Where we are, exactly: place, year, time of day]
  [The fact of this block, made visible: the object, food, sign or landmark in sharp focus]
  [Who's around: 1–3 locals doing something that fits, extras behind]
  [The narrator's own hand pointing at / holding / taking the detail, from the bottom right, when it helps]
  [POV style lock closing: mic windscreen (chest-cam), light, photoreal, no text]
  Check each image before animating: the fact is clearly visible, the mic windscreen is at the bottom (chest-cam), the light is hard and sunny, and there’s no readable text.
  Phase 4: Clips (Omni 1.2 Flash in Flow)
  Settings for every clip: Video → Frames, 9:16, Omni 1.2 Flash, 360p draft, length = the clip’s length from Phase 2, ×1. Put the clip’s first frame in Start. Template:
  Continuous single take filmed on [camera type], [where], with gentle natural walking movement.
  [0–3s] [first action: what the camera does and what the locals do]
  [3–7s] [the detail of this block shown clearly, the camera moving toward or across it]
  [7–10s] [a small closing move: turn, tilt or walk on, toward the next idea]
  The fluffy grey microphone windscreen stays visible at the bottom centre of frame the whole time. [Light], photoreal, realistic action-camera look.
  Audio: only ambient sound — [3–4 sounds that fit]. No speech, no narration, no music, no subtitles, no on-screen text.
  For the 1–2 clips with a local line, swap the last line of the template for this one:
  Audio: ambient sound — [3–4 sounds that fit]. At about [X]s, [who: e.g. a hurrying young man carrying a basket] nearly walks into the camera, looks into the lens and says in a casual British accent: "[the line, e.g. Sorry, mate!]". No other speech, no narration, no music, no subtitles, no on-screen text.
  Put the speaker’s action in the matching timestamp line too (for example [2–4s] a young man with a basket swerves around the camera), so the voice lands on his lips.
  Keep the timestamps inside the clip’s length. When a clip carries straight on from the previous one (the same walk), use the previous clip’s last frame as Start, or Extend, instead of a new first frame. Remake only the keepers at 720p.
  Phase 5: Edit
  1. Voiceover track first, from 0 s.
  2. Lay each clip under its block, trimmed to the block’s length (from the clip’s start). Hard cuts at block changes.
  3. Keep the clips’ ambient sound at about 25–30% under the voice. Add soft background music only if it doesn’t fight the voice.
  4. Local lines: where a local speaks, raise that clip’s sound to 100% for those 2–3 s and keep the voiceover silent there (slide the voice before or after the line if needed). Caption the local line too, if you burn in captions.
  5. Hook card at the top for the first 3–4 s: white bold text with a black outline, “POV: You live in [place, year]”.
  6. Optional burned-in captions, small and low.
  7. Export 9:16 at 1080×1920 (upscale the 360p drafts only for previews).
  8. Post with the Phase 1 caption.
  Tested example: Pompeii, 79 AD
  Tested end to end on Dec 23, 2026: 4 first frames in Flow (Nano Banana, free), 4 clips at 360p (Omni 1.2 Flash, 10 credits each), voiceover in ElevenLabs (“Dan”, v4), edited to a 36 s video.
  Block
  	Time
  	Voiceover
  	Shot
  	1
  	0.0–10.0
  	“Pompeii, August, 79 AD. This is my street. See those big stepping stones? So you don’t walk in the sewage. The carts squeeze between them.”
  	Chest-cam walk over the raised stepping stones; a donkey cart rolls through the ruts
  	2
  	10.0–18.9
  	“Breakfast is at the thermopolium, a street-food bar. Hot lentils, straight out of a jar in the counter. Fast food… two thousand years early.”
  	The owner hands a bowl of lentils across the mosaic counter; jars sunk into the counter
  	3
  	18.9–27.4
  	“The walls are covered in writing. Election posters, love notes, and someone reminding someone they still owe money. Some things never change.”
  	The narrator’s hand points at red painted notices; a local laughs at a scratched line
  	4
  	27.4–36.4
  	“And that’s Vesuvius. Nobody here even knows it’s a volcano. It’s just a mountain with great vineyards. That was my day. See you tomorrow.”
  	Pointing up at calm, green Vesuvius over the street; mules, kids, relaxed townspeople
  	What worked: the mic-windscreen line in every prompt kept the chest-cam look in all 8 generations; “No speech, no narration, no music” kept the clips clean for the voiceover; 10 s blocks of about 25 words fit Omni’s limit exactly.
  Added after the test, not tested yet: the 5-clip default (50 s, about 50 credits at 360p) and the 1–2 local lines spoken inside the clips.
---

In this guide, you will learn how to create your own first-person historical time-travel vlogs using free AI tools. Following this workflow, you can place your audience directly onto the streets of any historical era, such as Regency London in 1814 or Pompeii in 79 AD, filmed as though you were walking around with a portable camera.

First-person history shorts have become popular across platforms like YouTube Shorts, Instagram, and Facebook because they turn history into an immediate, boots-on-the-ground experience. Rather than looking at static archival images, viewers get a dynamic street-level view accompanied by a conversational, fact-checked voiceover.

## What you'll make

* A vertical 9:16 historical vlog exploring an everyday scene from a specific city and year.
* An immersive first-person viewpoint using either a chest-mounted camera or an eye-level walking angle.
* A fact-checked narration broken into balanced ten-second clips based on real historical details.
* Coordinated video scenes generated with realistic background audio and occasional spoken dialogue from locals.

## What you need

* Claude: Used to run the master prompt, plan your historical setting, write fact-checked script blocks, calculate shot timings, and guide the edit.
* ElevenLabs: Used to generate the narrator voiceover from your completed script blocks before visuals are produced.
* Google Flow: Used to generate first-frame images with Nano Banana and animate them into short scenes using Omni 1.2 Flash.
* Video editor: Used to assemble your voiceover track, position your generated clips, balance audio levels, and upscale the final export.

## Step-by-step

### Step 1: Set up your project in Claude

To begin, copy the master prompt provided above into a new Claude chat. There is no need to look for an external link; simply use the copy button on this page. Claude acts as your director and initiates Phase 0 by asking you seven setup questions. You will select your city, your historical year, video length (such as 30, 40, or 50 seconds), camera perspective, narrator voice, language, and initial render quality. You can choose specific settings like London in 1814 or accept the default recommendations.

### Step 2: Generate the fact-checked voiceover script

In Phase 1, Claude writes the voiceover narration before any visual generation begins. The script is structured in roughly 25-word blocks, each taking around ten seconds to speak. The first block serves as an immediate hook that establishes the location and year. Each following block introduces one concrete, observable historical fact—such as street conditions, traditional food, or local currency. Claude also identifies one or two moments where a local briefly speaks into the camera and generates the text for your opening hook card and caption.

### Step 3: Record and measure your voiceover

Take the written script blocks into a text-to-speech platform like ElevenLabs. Generate your voiceover in a single recording, leaving blank lines between each script block so there is a clean pause. Do not include the local dialogue lines in this voiceover recording, as those will be generated directly inside your video clips later. Once recorded, inspect the audio waveform to identify the exact start and end second for each block. Paste these timings back into Claude, which will output a precise clip table calculating the required length for each visual shot.

### Step 4: Create first frames in Google Flow

Open Google Flow to produce the starting frame for each scene in your table. Claude provides individual prompts designed for the Nano Banana model in a 9:16 vertical ratio. Each prompt applies a consistent style lock; for instance, the chest-cam style specifies a visible microphone windscreen at the bottom of the frame and hard daylight. Generate one image at a time and pause a few seconds between submissions to avoid triggering image usage limits. Review each image to ensure key historical objects are clearly visible and free from unreadable AI text.

### Step 5: Animate clips with Omni 1.2 Flash

Within Google Flow, switch to the Video tab, select Frames, and place your starting image into the Start slot. Set the model to Omni 1.2 Flash, select 9:16, and adjust the duration to match the exact length calculated from your voiceover block. Draft your clips at 360p to keep credit usage low. Claude provides camera movement instructions and ambient sound descriptions for each clip. For the one or two scenes where a local speaks, use the specialized prompt template that instructs Omni to produce the line on camera. Clear the Start slot before preparing your next clip, or use the final frame of the previous clip if you want a continuous walking shot.

### Step 6: Assemble, balance, and upscale

Import your voiceover track and video clips into your video editing software, or follow Claude's editing instructions in Phase 5. Place the voiceover on the timeline starting at zero seconds, then align each video clip underneath its corresponding audio block using hard cuts. Keep the ambient clip audio at roughly 25 to 30 percent volume so the voiceover stays clear, but raise it to 100 percent when a local character speaks. Add a bold title card over the opening three to four seconds, and export your completed project at 1080p.

## Tips for better results

* Draft at 360p before finalizing: Omni 1.2 Flash uses roughly one credit per second at 360p compared to three credits per second at 720p, so test your motion on draft settings before remaking your preferred shots.
* Maintain prompt locks: Keep the physical camera descriptions, such as the fluffy grey microphone windscreen, in every single prompt to preserve visual continuity across cuts.
* Pause between image generations: Submitting prompts too quickly in Google Flow can trigger temporary platform image usage limits, so wait a few seconds between requests.
* Keep local dialogue brief: Limit local spoken dialogue to one or two short interactions of two to five words so the video remains focused on the primary voiceover.

## FAQ

### What is the maximum duration for an individual clip?
Omni 1.2 Flash supports video clips up to ten seconds long. If a specific voiceover block runs longer than ten seconds, split that section across two distinct clips at a natural sentence pause.

### Why should the voiceover be recorded before generating video?
Generating the voiceover first allows you to measure the exact timing of every sentence. This ensures your animated clips in Google Flow match the narration without requiring awkward cuts or time-stretching.

### Can I generate the video clips directly in 1080p?
Google Flow renders drafts at 360p and higher quality clips at 720p. You will upscale the assembled project to 1080p vertical resolution during the final editing stage.

Watch the full video tutorial above to see the step-by-step workflow in action, and leave a comment below if you have any questions about creating your first history vlog.
