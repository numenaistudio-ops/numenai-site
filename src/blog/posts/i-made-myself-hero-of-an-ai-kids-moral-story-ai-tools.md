---
title: "I Made Myself the Hero of an AI Kids Moral Story with FREE AI Tools!"
description: "I Made Myself the Hero of an AI Kids Moral Story with FREE AI Tools!"
date: 2026-12-07
youtubeId: kRMCGvaKl0E
youtubeTitle: "I Made Myself the Hero of an AI Kids Moral Story with FREE AI Tools!"
category: Kids
autoImported: true
promptDocId: 1leaYG9BuZrdpvSEMFWSLomkW04r4-nb4ngKlpkM1KTk
articleSource: description
articleHash: 8199ecc6e30d
promptDocx: /assets/prompts/i-made-myself-hero-of-an-ai-kids-moral-story-ai-tools.docx
promptPdf: /assets/prompts/i-made-myself-hero-of-an-ai-kids-moral-story-ai-tools.pdf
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

I Made Myself the Hero of an AI Kids Moral Story with FREE AI Tools!

*The master prompt is in the box above. Copy it, or download it as Word, PDF or text.*

What if you could turn yourself into an animated character and create your own children's story with a meaningful life lesson?

In this tutorial, I'll show you how to create a complete AI-animated kids story using Google Flow, Claude AI, ElevenLabs, and CapCut. You don't need to draw characters, animate scenes manually, or have professional animation skills.

For this demonstration, I turned myself into the main character, a little boy with glasses and a red cap, and created a heartwarming story about friendship, honesty, and admitting your mistakes.

The master prompt does most of the creative planning for you, including the story, characters, dialogue, poem, scene breakdowns, image prompts, video prompts, narration, and background music.

What You'll Learn

- How to use the FREE AI Kids Story Master Prompt
- How to turn your own photo into an animated character
- How to plan children's stories using Claude AI
- How to generate meaningful moral story ideas
- How to create consistent AI characters with Google Flow
- How to design adorable animal characters
- How to create first-frame images for every scene
- How to maintain character and scene consistency using reference images
- How to animate images using Google Flow
- How to create a complete animated story with multiple scenes
- How to generate warm storyteller narration with ElevenLabs
- How to create background music using Google Flow Music
- How to edit and combine everything in CapCut

AI Tools Used

Claude AI – Story planning, moral lessons, character descriptions, poems, scripts, and image/video prompts.

Google Flow – Character creation, first-frame images, and AI video animation.

ElevenLabs – Warm storyteller narration and voice generation.

Google Flow Music – Background music generation.

CapCut – Final editing, clip arrangement, and audio synchronization.

The Complete AI Kids Story Workflow

## The master prompt guides you through the entire creation process

1. Story Planning: Choose your video duration, clip lengths, animation resolution, moral lesson, and story setting.
2. Character Creation: Turn your own photo into an animated character and design additional characters using reference images.
3. Story Development: Generate a complete children's story with a meaningful lesson, dialogue, and a rhyming poem.
4. Scene Planning: Break the story into individual clips with detailed image and animation prompts.
5. First-Frame Images: Generate consistent images for every scene using character reference sheets.
6. AI Animation: Animate your first-frame images using Google Flow's Frames workflow.
7. Narration: Generate a warm storyteller voiceover using ElevenLabs.
8. Background Music: Create music that matches the mood of your animated story using Google Flow Music.
9. Final Editing: Combine the scenes, narration, and music using the CapCut editing guide.

For this demonstration, the story features Kai, his little goat Pip, and an elderly tortoise named Old Moss. When Kai accidentally damages Old Moss's carefully built shell arrangement, he has to decide whether to hide his mistake or take responsibility and fix it.

The lesson: When you make a mistake, don't hide or pretend. Say sorry, make things right, and take care of your friendships.

Note: The master prompt is free to use. AI tools may have free-tier limits, daily credits, or subscription requirements, and availability can change. Generation results may also vary.

If you enjoy AI animation, children's storytelling, and creative AI tools, give this video a thumbs up and subscribe for more tutorials!

## Chapters

- **00:00** Create Animated Kids Stories with AI for FREE
- **00:40** Get the FREE AI Kids Story Master Prompt
- **01:15** Plan Your Story with Claude AI
- **02:15** Turn Yourself into an Animated Character
- **03:15** Choose Your Moral Lesson and Story Setting
- **04:25** Generate the Complete Kids Story and Poem
- **05:25** Create Your Characters with Google Flow
- **06:40** Generate Consistent Character Reference Images
- **07:35** Create First-Frame Images for Every Scene
- **09:15** Generate the Remaining Scene Images
- **10:20** Animate Your Story with Google Flow
- **11:15** Generate AI Animation Clips Using Frames
- **12:45** Create Storyteller Narration with ElevenLabs
- **14:05** Generate Background Music with Google Flow Music
- **14:55** Get the Complete CapCut Editing Guide
- **15:35** Watch the Final Animated Kids Story
- **17:50** Get the Master Prompt and Final Thoughts
