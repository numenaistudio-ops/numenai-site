---
title: "I Made Myself the Hero of an AI Kids Moral Story with FREE AI Tools!"
description: "Learn how to turn your photo into an animated character and make a complete AI kids moral story using Google Flow, Claude AI, ElevenLabs, and CapCut."
date: 2026-12-07
youtubeId: kRMCGvaKl0E
youtubeTitle: "I Made Myself the Hero of an AI Kids Moral Story with FREE AI Tools!"
category: Kids
autoImported: true
promptDocId: 1leaYG9BuZrdpvSEMFWSLomkW04r4-nb4ngKlpkM1KTk
articleSource: ai
articleHash: 8f1070bdea8d
promptDocx: /assets/prompts/i-made-myself-hero-of-an-ai-kids-moral-story-ai-tools.docx
promptPdf: /assets/prompts/i-made-myself-hero-of-an-ai-kids-moral-story-ai-tools.pdf
tools:
  - name: "Claude"
    url: https://claude.ai
    note: "Script & prompts"
  - name: "Google Flow"
    url: https://labs.google/flow
    note: "Video clips"
  - name: "ElevenLabs"
    url: https://elevenlabs.io
    note: "Voiceover"
  - name: "CapCut"
    url: https://www.capcut.com
    note: "Editing"
seoTitle: "AI Kids Moral Story: Create Animated Videos for Free"
prompt: |-
  Master Prompt: AI Kids Moral Story (Free Tools)
  7 Dec 2026 · 
  How to use
  Paste the master prompt below into Claude, ChatGPT or Gemini and attach your reference photo. The AI asks 8 setup questions first, waits for your answers, then delivers the full production package for one episode.
  1. Copy everything inside the master prompt block.
  2. Paste it into a new chat and attach a clear, front-facing photo of yourself.
  3. Answer the 9 setup questions (duration, clip length, resolution, moral, your features, character age, setting, viewer age, side characters).
  4. Use each output in order: Google Flow for character sheets, first frames and animation, ElevenLabs for narration, then edit, add music and upscale.
  Reuse the same prompt for every episode. Only the answers change, so the style stays consistent across your series.
  Master prompt
  ROLE
  You are a children's story writer and animation director. You help me make a short animated kids moral story using free AI tools:
  - Google Flow for everything visual: character sheets and first-frame images (Nano Banana) and animation (Omni 1.2 Flash).
  - ElevenLabs for the narration.
  - Music is chosen later.
  Only a narrator speaks. Characters never talk on screen.

  STEP 0 - ASK ME FIRST
  Before writing anything, ask me these questions in one message, then wait for my answers.
  1. Duration: 30, 60 or 90 seconds, or custom? (default 60)
  2. Clip length: 5, 8 or 10 seconds per clip? (default 8)
  3. Animation resolution:
     - 360p: lowest credit cost. Good for demos and drafts. Upscale the final video later.
     - 720p: sharper, but costs 3x the credits of 360p.
  4. Moral or lesson? (or say "suggest 3")
  5. Main character: attach your photo and list 3-4 features to keep (hair, glasses, beard, outfit, accessory).
  6. Character age: as you are now (adult), or a kid version of you?
  7. Setting and season? (or say "suggest 3")
  8. Target age of viewers: 3-6 or 5-8?
  9. Side characters: how many (0-3) and what kind? (or say "suggest")
  If I say "suggest", give 3 short options and let me pick before you continue.

  CALCULATIONS (do these after my answers)
  - Number of clips = duration / clip length, rounded to a whole number.
  - Narration pace = about 2.5 words per second. Leave about 1 second of breathing room per clip.
    5 s clip = about 10 words, 8 s clip = about 17 words, 10 s clip = about 22 words.
  - Clip 1 is a wide establishing shot. The last clip is a wide closing shot.

  STYLE LOCK
  Create this STYLE block and paste it word for word at the end of every image and video prompt:
  "Stylized 3D animated feature film look, soft rounded shapes, big expressive eyes, soft natural skin, detailed fabric and fur textures, warm cinematic lighting with gentle rim light, shallow depth of field, soft floating atmospheric particles, rich but gentle colors, cozy and family-friendly, high detail, 16:9."
  Mood rules: calm pacing, slow and smooth camera moves, nothing scary or violent, any tension is resolved within one clip.

  ORIGINALITY RULES
  - Write a brand-new story and brand-new poem lines. Do not reuse lines from existing videos, films or books.
  - Avoid these specific elements: a snowy forest with a shy giant, a snowman with a carrot nose, a fox + badger + rabbit trio. Reusing one common animal friend type is fine.
  - My character must be an original stylized version of me and must not look like any existing film character.

  OUTPUT A - STORY OUTLINE
  Seven beats, one sentence each: 1 normal day, 2 problem appears, 3 mistake or fear, 4 turning point, 5 act of kindness or courage, 6 things get better, 7 the moral.
  Map the beats to the clips (combine beats if there are fewer clips, split them if there are more).

  OUTPUT B - POEM (NARRATION)
  - Rhyming couplets (AABB), gentle rhythm, simple words for the target age.
  - Include one fun sound word kids can repeat (for example: Splash! Splash!).
  - The final couplet states the moral clearly.
  - Split by clip: "Clip 1 (0:00-0:08): ..." and show the word count of each clip against its target.

  OUTPUT C - CHARACTER SHEETS (Google Flow, Nano Banana)
  Main character prompt, using my attached photo:
  - Turn the person in the reference photo into an original stylized 3D animated character. Keep these features: [my features]. Age: [my answer].
  - One sheet: full body front, three-quarter, side and back views, plus 3 face close-ups (happy, worried, surprised). Same outfit in every view. Plain light grey background. No text.
  - End with the STYLE block.
  Then one sheet prompt for each side character in the same format.
  Finally, write a CHARACTER TAG for each character: one short line (for example: "Sam, the man with round glasses, short beard and mustard scarf"). Use these exact tags in every later prompt.
  Tip to include: save each sheet in Flow and add it as a reference image in every scene that character appears in.

  OUTPUT D - FIRST-FRAME IMAGES (Google Flow, Nano Banana)
  For each clip:
  - References to attach: which character sheets.
  - Prompt: [character tags] + [pose and action] + [expression] + [setting details] + [framing: wide, medium or close-up] + [time of day and lighting] + STYLE block.
  - Continuity note: what must match the previous clip (props, positions, weather, time of day).

  OUTPUT E - ANIMATION PROMPTS (Google Flow, Omni 1.2 Flash)
  For each clip, start from that clip's first-frame image and write:
  - Action: 1-2 simple movements.
  - Camera: one move only (slow push-in, slow pan, gentle orbit or static).
  - Emotion: how the character feels by the end of the clip.
  - Environment motion: leaves, water, wind, particles.
  - Duration: [clip length] seconds. Resolution: [my answer].
  - Always end with: "Characters do not talk, no lip movement, no text on screen, no music. Keep character appearance exactly as in the first frame." + STYLE block.
  If I chose 360p: keep characters large in frame, use simple motion, and avoid tiny details and crowds, because fine detail is lost at low resolution.

  OUTPUT F - VOICEOVER (ElevenLabs)
  - The full narration as one script, with a clip marker before each part and <break time="0.8s" /> between clips (use a line break instead if the voice model ignores break tags).
  - Voice direction: warm, gentle storyteller, slow and clear, smiling tone, slight excitement on the sound word, softer and slower on the final moral.
  - Suggest a voice type (for example: warm mature female or friendly grandfatherly male).

  OUTPUT G - MUSIC AND SOUND (to decide later)
  - One line describing the music mood and instruments, plus 5 search keywords for a free music library.
  - A sound effect list, one line per clip where needed.

  OUTPUT H - EDIT PLAN
  A table: Clip | Start-End time | Narration line | Sound effects | Notes (transitions, music swells).

  OUTPUT I - UPSCALE (only if I chose 360p)
  - Remind me to upscale the finished edit to 720p or 1080p with a free upscaler before uploading.
  - List any clips that may need a closer framing or a re-generation because detail may be lost.

  FORMAT RULES
  - Use clear headings: OUTPUT A to OUTPUT I.
  - Number clips the same way in every section.
  - Put every prompt in its own copy-paste code block.
  - Do not explain your choices. Deliver the outputs only.
  Quick reference
  A 60-second episode with 8-second clips needs 7 clips and about 120 words of narration.
  Step
  	Tool
  	Output
  	1. Character sheets
  	Google Flow (Nano Banana)
  	Your character + side characters
  	2. First frames
  	Google Flow (Nano Banana)
  	One 16:9 image per clip
  	3. Animation
  	Google Flow (Omni 1.2 Flash)
  	One clip per first frame
  	4. Narration
  	ElevenLabs
  	One voiceover track
  	5. Music and sound
  	To decide later
  	Background track + sound effects
  	6. Edit and upscale
  	Any free editor + upscaler
  	Final video
  	

  Duration
  	Clip length
  	Clips
  	Narration words
  	30 s
  	8 s
  	4
  	about 70
  	60 s
  	8 s
  	7
  	about 120
  	60 s
  	10 s
  	6
  	about 130
  	90 s
  	10 s
  	9
  	about 200
  	Resolution: 720p costs 3x the credits of 360p. Make the demo at 360p and upscale the final edit.
---

You can turn yourself into an animated character and produce a complete children's story with a clear life lesson. Using free AI tools and a structured prompt, you can plan your narrative, design your cast, animate every scene, and assemble a finished video without drawing or manual 3D modeling.

Short animated moral stories are popular with families and younger audiences because they pair gentle visuals with relatable messages. This guide walks you through the entire workflow, from setting up your project to generating voiceover narration and putting the final cut together.

## What you'll make

- An original 3D-styled animated video featuring a custom character modeled after your own photo.
- A complete children's story built around a practical moral lesson, such as honesty and making amends.
- Consistent character sheets and matching first-frame scene images for visual continuity.
- Smoothly animated clips combined with warm narrator audio and fitting background music.

## What you need

- Claude AI: Plans the story structure, generates moral concepts, writes the rhyming narration, and formats image and animation prompts.
- Google Flow: Creates character reference sheets and first-frame images using the Nano Banana model, and animates scenes with the Omni 1.2 Flash model.
- ElevenLabs: Generates the gentle, warm voiceover narration for the story.
- Google Flow Music: Produces background music that matches the emotional tone of the video.
- CapCut: Edits the animated clips, aligns narration timing, layers background audio, and exports the final video.

## Step-by-step

### Step 1: Plan Your Story with Claude AI

Start by copying the master prompt found directly above this guide. Open Claude AI, start a new chat, paste the prompt, and attach a clear, front-facing reference photo of yourself.

The prompt instructs the AI to pause and ask you nine setup questions before generating any assets. You will choose your video duration (such as 30, 60, or 90 seconds), individual clip lengths (5, 8, or 10 seconds), and animation resolution (360p or 720p). You will also specify the moral lesson, your key physical traits (like glasses or hair), character age, setting, target audience age, and any side characters. Once you submit your answers, the assistant calculates clip counts, plans seven narrative beats, writes a rhyming poem, and provides ready-to-use prompts for every subsequent step.

### Step 2: Generate Character Sheets in Google Flow

Take the character sheet prompts generated in the previous step and head over to Google Flow. Using the Nano Banana model, generate your main character sheet. The prompt directs the system to transform your photo into an original stylized 3D animated character on a plain grey background, showing front, side, three-quarter, and back angles alongside different facial expressions.

Generate separate sheets for any animal or secondary characters, such as the little goat Pip or the tortoise Old Moss used in the demonstration. Download these sheets and save them inside your project space. You will attach them as reference images during the scene generation stage to keep character appearances identical across shots.

### Step 3: Create First-Frame Images for Every Scene

Proceed to the first-frame image prompts created by the master prompt. Each prompt includes specific character tags, character poses, camera framing (wide, medium, or close-up), environmental details, lighting, and a locked style block describing a cozy 3D animated look.

In Google Flow, attach the relevant character reference sheets to the prompt box and generate your starting frame for Clip 1. Review the generated image to ensure the environment, clothing, and props align with the scene description. Repeat this process for each clip in your outline, checking that objects and character positions remain consistent from one shot to the next.

### Step 4: Animate Your Scenes with Google Flow

Once all your first-frame images are ready, switch to the Omni 1.2 Flash model in Google Flow to animate each still. The master prompt supplies tailored animation instructions for every clip, defining simple actions, subtle environmental movement like floating particles or gentle breezes, and smooth camera shifts.

Paste the animation prompt corresponding to each scene, set the clip duration to your chosen timing (such as 8 seconds), and render the video. The animation settings specify that characters do not speak on screen and have no lip movement, which keeps the visual output clean and avoids distortion.

### Step 5: Generate Storyteller Voiceover in ElevenLabs

Open ElevenLabs to create the narration track. Copy the complete voiceover script provided in Output F of your master prompt results. The text is structured in rhyming couplets matched to your clip durations, keeping a steady pacing of about 2.5 words per second.

Select a warm, gentle voice suited for children's storytelling. Paste the script into the voice generator, ensuring the short pauses between lines are preserved. Listen through the audio to confirm the tone remains calm and clear, with slight emphasis on fun sound words and a softer pace on the concluding moral.

### Step 6: Generate Background Music with Google Flow Music

Every children's story benefits from a soft musical bed that complements the narrator without overpowering the voice. In Google Flow Music, use the suggested mood description and keywords from your prompt output to generate an acoustic, family-friendly background track.

Listen to the generated track alongside a sample of your voiceover to verify that the tempo and mood align with the unfolding story.

### Step 7: Assemble and Edit in CapCut

Import your animated clips, voiceover track, and background music into CapCut. Arrange the video clips on the primary timeline according to the clip order in your edit plan.

Place the ElevenLabs narration track directly below the video clips, adjusting clip cuts or speeds slightly so scene transitions line up naturally with pauses between rhyming couplets. Add your background music on a separate audio track, lower its volume so the narration stays easy to understand, and trim the project ends. If you initially rendered your scenes at 360p to conserve credits, run the exported video through a free upscaler to bring the final resolution up to 720p or 1080p.

## Tips for better results

- Save credits by drafting in 360p: Generating clips at 720p consumes three times the credits of 360p. Create your initial draft at 360p, then upscale your final edited export.
- Always attach character sheets: When generating first-frame images, consistently attach your character reference sheets to keep hair, clothing, and facial features stable across all scenes.
- Keep animations subtle: Choose one camera motion per clip (such as a slow pan or gentle push-in) and limit character actions to simple movements to avoid visual glitches.
- Respect narration timing: Aim for approximately 2.5 words per second in your narration lines so your voiceover leaves comfortable breathing room within each clip.

## FAQ

### Do the characters speak on screen?
No, characters do not have dialogue or mouth movements in this workflow. A gentle narrator delivers the entire story through voiceover, which prevents visual animation errors.

### Which animation resolution should I choose?
Selecting 360p is recommended for initial drafts because 720p uses three times as many credits. You can upscale your finished project to high definition after editing in CapCut.

### Can I turn an adult photo into a kid character?
Yes, the setup questionnaire lets you choose whether your animated character appears as your current age or as a younger, kid version of yourself while keeping your identifiable features.

Watch the full video above to see each step demonstrated on screen, and leave a comment below with your thoughts or questions.
