---
name: local-song-reel
description: Turn a set of walking/travel video clips into an original local song reel end to end — inspect the footage, research the places shown, write lyrics grounded only in what was filmed, generate the song with Suno, then edit the clips to the adopted take with lyric telops aligned to the actual vocal timing. Use when the user shares video material from a walk or trip and asks for a song, lyrics, a music reel, or a "local song" about the places in the footage.
---

# Local Song Reel

Make an original song about a real walk, from the user's own footage, and finish it as a vertical lyric reel. The footage is the source of truth: the route, the order of places, and the details in the lyrics all come from what was actually filmed.

## Workflow

### 1. Inspect the material

- Download or open every clip at original quality. Chat attachments often downscale video; prefer a shared folder (e.g. Google Drive) when the user offers one.
- Extract frames (start / middle / end of each clip) and read them. Build a clip-to-subject map: file name, duration, what is shown.
- Note metadata when available: creation time and GPS give the route order and direction. Sort clips by capture time, not file name alone.
- List what is **not** in the footage. Never put a place, food, or event in the lyrics that the material does not show and the user did not mention.

### 2. Research the places

- Look up each named place on the web: official pages first (city, facility, shop), then local sources.
- Collect a few verifiable hooks: founding year, opening date, history, reading of unusual names. Check readings of shop/place names carefully — a wrong reading in the lyrics is the most common failure.
- Treat local lore as lore. Mark anything unconfirmed instead of stating it as fact.

### 3. Write the lyrics

- Structure that works for a 2-minute song: Verse 1 (6 lines) / Chorus (4) / Verse 2 (6) / Outro (6). Each line is one filmed subject, in route order.
- Use concrete nouns from the footage (signs, buildings, trees, roads) rather than generic scenery words.
- Avoid repeating a concept the user already used in an earlier song; ask or check when a series exists.
- Produce two versions:
  - **Display version** (kanji/kana mix as normally written) for telops and captions.
  - **Suno version** in kana only, because Suno misreads kanji. Write every reading explicitly, including numbers and English names as katakana.
- Show the draft and get approval before generating. Title, style text, and any line the user wants changed are settled here, not after generation.

### 4. Generate with Suno

- Use Advanced/Custom mode: title, kana lyrics, style text. Keep one consistent style across a series so songs sound like a set.
- Generate once (two takes), present both, and let the user pick. Do not regenerate or download the unchosen take without being asked.
- Download only the adopted take's MP3. Verify size and duration locally and save it where the user keeps music.

### 5. Edit the reel

- Canvas 1080×1920, source frame rate (usually 24 fps). Map clips to lyric lines in route order; slow a clip slightly (`setpts`) rather than freeze-framing when it is shorter than its line.
- **Align telops to the actual vocal, never to even spacing.** Transcribe the adopted MP3 with word timestamps (e.g. faster-whisper, language set, no VAD, the kana lyrics as initial prompt) and take each line's start from the first word of that line. Leave instrumental gaps with no telop.
- Telop style: display-version lyrics, large, bold, white with a dark outline, two lines split at the phrase break. Position them so they do not cover signs or faces — lower-center usually beats dead center. A black background box is a last resort; moving the text is cleaner.
- If the outro music runs long, fill it with walking shots instead of one long static cut. End on the destination shot with the title.
- Render segments one input at a time, then concat and burn subtitles. Opening every clip in one ffmpeg filter graph can OOM.
- Verify before delivering: duration matches the song, audio and video both start at 0, and extracted frames at several lyric times show the right clip, readable telop, and no overlap with signs.

### 6. Cover and caption

- Cover: a collage of frames from the reel (2×3) with a dark center band carrying the title and series name, matching earlier covers in the series if any. Keep key text inside the vertical safe zone (center 240–1680 px of 1920) so profile-grid cropping does not cut it.
- Caption: what was walked, the places in order, that the song was made with Suno, and one question inviting recommendations for the next song. Ask for the user's preferred places rather than telling them to send some.
- Show the exact caption text for approval before anything is posted. Posting itself is the user's step unless they ask otherwise.

## Rules

- Never fabricate experiences: no food eaten, conversations, or impressions that are not in the footage or the user's words.
- Numbers (dates, years, counts) come from the research step and stay attached to their source facts.
- One generation, one download, unless the user asks for more. Respect plan limits (credits, monthly downloads) and report what the UI showed.
- Deliver files, not descriptions of files: attach or link the finished MP4, cover, and MP3 in the message that says they are ready.
