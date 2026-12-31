---
name: vertical-reel-pipeline
description: Turn one long recording (lecture, recitation, sermon, interview, podcast) into a publish-ready vertical 9:16 short whose captions match the spoken words exactly. Use when the deliverable is a Reel, Short or TikTok cut from a longer source and a misquoted word is unacceptable.
license: Commercial use by the buyer. Resale or redistribution of this file is not permitted.
---

# Vertical reel pipeline

One long recording in, one vertical short out: a chosen segment, captions that say exactly what was said, a layout that stays readable over moving footage, and the metadata to publish it.

The hard part is not the edit. It is the caption. A reel that misquotes the speaker is worse than no reel.

## 1. Inputs to collect before you start

| Input | Why it matters |
| --- | --- |
| Source file or link | The only source of truth for the words |
| Language and dialect | Caption spelling, and whether to keep dialect wording |
| Platform | YouTube Shorts, Instagram Reels, TikTok: safe areas and length differ |
| The one idea | If you cannot say it in one sentence, the segment is wrong |
| Attribution | Speaker, event, year, source. Never guess it |

If the attribution is unknown, ask. Do not invent a speaker, a venue or a date.

## 2. Choose the segment

- 20 to 45 seconds. Under 20 has no room for a thought; over 45 loses the loop.
- Start on a sentence start, end on a completed thought. Never start or end mid-word.
- Prefer the emotional peak, the turn, or the line someone would repeat.
- If the source opens with an intro, music or a title card, find where the real content starts first.
- If the strongest moment depends on a word you cannot verify by ear, pick the next strongest moment. Do not guess the word.

Write the choice down before cutting: start timecode, end timecode, first words, last words.

## 3. Caption rules (the part buyers pay for)

1. **Verbatim.** Transcribe what was said, not what should have been said. No paraphrasing, no grammar cleanup, no adding words to make a sentence flow.
2. **Unclear word = different cut.** If you cannot hear a word clearly enough to be certain, cut the segment so it is not in the reel, or choose another segment. A caption you are not sure of never ships.
3. **Line breaks.** Two lines maximum. Around 30 characters per line for Arabic, 38 for Latin scripts. Never split a word across lines.
4. **Timing.** Each caption stays 1.2 to 4 seconds, in sync within about 150 ms. Re-read the frame where a caption changes: the new words should appear as they are spoken, not after.
5. **Numbers.** Western digits (1, 2, 3) for readability, even in Arabic text.
6. **Punctuation.** Keep the speaker's pauses visible with commas and full stops rather than adding dashes and ellipses.

## 4. Layout

- Frame: 1080 x 1920, 9:16.
- Keep the top 12% and the bottom 25% clear. Platform buttons and captions live there.
- Put the caption block in the calmest part of the frame. Over busy footage, add a black scrim at 40 to 60% under the text, feathered at the edges.
- Background motion: a slow drift only. If the background moves faster than the eye can follow, the words lose.
- One accent element at most: a thin line, a small source label, nothing more.

## 5. Export

- Container: MP4, h264 video, aac audio.
- 1080 x 1920, 30 fps, 8 to 12 Mbps.
- Length 60 seconds or less.
- Loudness about -14 LUFS, peaks at or below -1 dB.
- No letterboxing, no pillarboxing, no black bars baked in.

## 6. Metadata

- Title, 60 characters or fewer, carrying the hook, not the description.
- Description: one line on what the clip is, then the attribution and source.
- 3 to 5 hashtags, all relevant. No hashtag walls.

## 7. Quality gate before delivery

- [ ] Every caption word is audible in the audio at that moment
- [ ] Captions are verbatim against the source, checked line by line
- [ ] No caption is cut by a platform UI element
- [ ] Text readable on a 360 px wide phone screen
- [ ] First frame already carries the hook
- [ ] Length, resolution and loudness match the spec above
- [ ] Attribution is sourced, not assumed

## 8. What you deliver

1. The cut sheet: source timecodes in and out, plus the reason for the choice.
2. The rendered file, named `source_topic_length.mp4`.
3. The caption file, if the platform takes one.
4. The metadata block: title, description, hashtags, attribution.

## Failure rules

- Do not deliver a reel whose captions you could not verify. Say which segment failed and offer the next one.
- Do not stretch a segment to hit a length. Pick a segment that already fits.
- Do not add music over speech unless the brief asks for it; it makes the words harder to verify.
