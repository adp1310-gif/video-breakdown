---
name: video-breakdown
description: Take a reference video (link or file) and give back a full, measured breakdown of everything in it - idea, story, script, vibe, style, shot list, camera, colour grade, typography, text animation, motion and micro-animations, easing, physics, transitions, effects, edit rhythm, music and sound, how it was probably made, and what to copy. Asks for the video if none was given. Use whenever someone shares a video, reel, short, ad, launch film, intro or trailer and wants it analysed, studied, broken down, understood "frame by frame", or asks "what style is this", "how did they make this", "why does this work", "study this reference", "I want to make something like this". Also use as the first step before recreating a reference in someone's own style. Not for rating the pacing of the person's own edit, and not for rebuilding a video (do the breakdown here, then hand over).
---

# Video breakdown

Someone has a video they admire. Your job is to explain it so completely that a person who never saw it could brief a
team to make one that feels the same. That means both halves: **why it works** (idea, story, words, feeling) and **how
it works** (shots, colour, type, motion, sound, in numbers).

Two things make a breakdown bad, and both have happened before:
- **Too few frames.** The overall style is right but the details are wrong, because fast moments were judged from a
  handful of stills. The first seconds, glitch effects, gradients and text entrances are where this bites.
- **Only surface.** A list of effects with no account of what each one does for the viewer.

## 1. Get the video

If the person already gave a link or file, start. Don't ask anything you can find out by looking.

If not, ask in one short message:

> Send me the reference video: a link (YouTube, Instagram, X…) or a file.
> If you like, also tell me what you love about it, and whether you plan to make something from it.

The second line is optional. If they don't answer it, carry on.

**Long videos (over about 5 minutes):** ask which part matters, unless they said. If they leave it to you, take the first
5 minutes with `--end 300` and say so.

**Several videos:** one study folder each, then one extra section on what they share and where they differ. What repeats
across all of them is the style; the rest is one-off.

## 2. Measure it

Pick a study folder: the project's existing place for style studies if it has one, otherwise
`video-breakdowns/<short-name>/` in the current folder.

```bash
python3 <skill-dir>/scripts/breakdown.py analyze "<link or file>" --out "<study-folder>"
```

`<skill-dir>` is the folder this file is in. If numpy or Pillow is missing, use `uv run` instead of `python3`. Expect one to
three minutes for a one-minute film; give the command a 10-minute limit.

**Check the transcript against the captions on screen,** above all the hook line and the brand name, which are the words
Whisper gets wrong most. To fix it, rerun with `--names "Brand, Person"`, then `--language`, and only then
`--whisper-model medium` (a 1.5 GB download the first time).

**Check the cuts too.** The tool is good, not perfect: fast redrawn animation can read as cuts, and a cut inside a flash can be
missed. Rerun with `--add-cuts 22.88 --drop-cuts 8.0,27.12` and every number, table and sheet is redone to match.

**If the download fails:**
- Instagram often wants a login. Ask the person to download the reel and send the file. The alternative is
  `--cookies-from-browser chrome`, which uses their logged-in browser, so get a clear yes first.
- Don't use paid scraping services. Don't work around private or paid content.

## 3. Look at it properly

Read `facts.md` first, then actually open the pictures, in this order:

1. `sheets/auto_overview.jpg`: the whole film at once. Get the arc.
2. Every `auto_timeline_*` sheet. All of them; skipping some is how beats get missed.
3. `auto_shots_*` and `auto_cuts_*`: what each shot is, and what really happens across each cut. With very short shots the
   cuts sheets show both, so skim the others. With long takes, the shots sheets split each take at its scene changes.
4. A handful of `stills/` at full size, for fonts, texture, shadows, edges and grain.

Then **zoom in, every frame**, on:
- the first 3 seconds
- every range listed under "Look closer here" in `facts.md`
- one example of each way text arrives and leaves
- each distinct effect or transition (glitch, whip, morph, light leak, gradient move, 3D turn)
- the ending

```bash
python3 <skill-dir>/scripts/breakdown.py zoom "<study-folder>" --from 2.9 --to 3.6                       # every frame
python3 <skill-dir>/scripts/breakdown.py zoom "<study-folder>" --from 5 --to 6 --crop 10%,40%,80%,20%    # one element
python3 <skill-dir>/scripts/breakdown.py zoom "<study-folder>" --from 5 --to 5.2 --grid                  # lines every 10%, to read text size and position
```

Keep a zoom to about a second, and use `--every 2` for 60 fps files. Ten to twenty zooms cover most short films: one per
distinct technique, not one per occurrence. If a sheet raises a question, zoom tighter rather than guess.

When the video's appeal is its motion, measure two to five signature moves so the report can give a real ease and
duration instead of "smooth":

```bash
python3 <skill-dir>/scripts/breakdown.py track "<study-folder>" --at 3.5 --box 15%,20%,14%,9% --from 3.1 --to 4.0
```
`--box` is x,y,w,h around the element at a moment (`--at`) when it's sharp, in % of the frame or full-size pixels. **Open the
picture it saves and check the red box followed the right thing**; it happily follows a phone when you meant the message
on it. It refuses when the result makes no sense. Then count frames on a zoom sheet instead, and say that's what you did.

**Sound.** You can't hear. Use a listening tool if this session has one (for example earshot: `timeline`, then `describe`) and
point it at the original video, not at `audio/audio.wav`, which is a small mono copy for the transcript. Otherwise rely on the
levels, quiet gaps, dips, bass jumps and spectrogram, and mark instrument, genre and sound-effect claims as
guesses. Don't send the video or its audio to an outside service without asking.

Read `references/what-to-look-for.md` now. It lists the questions to answer for each part of the film, plus extras by type
(talking head, motion graphics, hand-drawn, AI film, lyric video, interface demo).

## 4. Write the breakdown

Follow `references/report-template.md` and save it as `BREAKDOWN.md` in the study folder.

What makes it useful:

- **Every claim points at a moment.** "Words land 15% too big and shrink over 4 frames (3.33 s)" can be rebuilt.
  "Dynamic text animation" can't.
- **Tie each choice to its effect on the viewer.** Not just "the music stops at 41.0 s", but "the music stops so the last
  line lands in silence".
- **Keep measured, seen and guessed apart.** Numbers from the script are measured. Things read off frames are seen. Fonts,
  software, lenses and sound sources are usually guesses: mark them *(guess)*. People build from these reports, so a
  confident wrong font costs them a day.
- **Check the script's numbers against your eyes.** A whip or a flash can be counted as a cut, and a dissolve or match cut
  can be missed. Correct the count in the report. A tempo marked weak stays out, or goes in as a guess.
- **Show it.** Embed the overview sheet, the palette and three to six zoom sheets next to the points they prove.
- **Say each moment once.** Explain it fully where it matters most and point to it elsewhere ("the flash, section 9"). About
  1,000–1,500 words suits a reel under 20 seconds, 2,500–4,000 a one-minute film. Cut filler, not detail.
- **People:** name someone only if the film or its post names them. Otherwise describe their role ("a 1930s scientist in a
  lab coat").
- **Plain words.** The reader may be a marketer, not an animator. Explain a term the first time: "on twos (each drawing
  held for 2 frames)".
- **Song lyrics:** describe what they're about and when they fall. Don't write them out.

Before you show it, reread it against the frames: every shot is in the shot list, the times match, no section is filler, and
the opening and the ending are both covered in detail.

## 5. Hand it over

Reply in chat with a short version, not the whole report:

1. The idea in one or two sentences.
2. Why it works: the three to five choices that matter most, each with its time.
3. The vibe in a few words, plus the palette.
4. Anything you couldn't verify.
5. A link to `BREAKDOWN.md` and the overview sheet.

**If they already said they want to make their own version,** write the "Making ours" section before you hand over: which parts
of the style to carry over, what to leave behind (their brand, footage, song and jokes are theirs), and two or three
directions for the story. In chat, give the directions in a line each and ask which one feels right. Agree the story before
anyone builds. Copy the craft, not the content.

**If they haven't said,** ask what they want to do with it.

Don't start building a video from this skill. Once the direction is agreed, use whichever video-making skill fits.
