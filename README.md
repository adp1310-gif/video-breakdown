# Video Breakdown

**Give it a video you admire. Get back how it works.**

A skill for Claude (and any agent that reads `SKILL.md` skills). It asks for a reference video, studies it frame by frame,
and writes a full breakdown: idea, story, script, vibe, style, shot list, colour grade, type, text animation, motion and
easing, transitions, effects, rhythm, sound, how it was probably made, and what to copy.

![The whole film in one picture, made by the skill's script](media/overview.jpg)

*The overview sheet the script makes for every film.*

## Why it's more than "describe this video"

Asked cold, an AI looks at a few stills and writes adjectives. This skill measures first, then looks closely where it matters.

| | |
|---|---|
| **Measured** | every hard cut, shot lengths, pace, palette, black level and tint, loudness, tempo, quiet gaps, words a minute |
| **Looked at** | the whole film on timestamped sheets, 8 frames around every cut, full-size stills for type and texture |
| **Zoomed** | every frame of the opening, the ending, each text entrance and each effect |
| **Tracked** | signature moves, followed and matched to a named ease with its real duration |
| **Honest** | measured facts, things seen and guesses are kept apart, so nobody builds on a made-up font name |

## Install

```bash
git clone https://github.com/adp1310-gif/video-breakdown ~/.claude/skills/video-breakdown
```

It needs [ffmpeg](https://ffmpeg.org) and Python 3.9+ with `numpy` and `Pillow` (or [uv](https://docs.astral.sh/uv/), which
fetches them for you).

Optional:
- `yt-dlp` or `uv`, to take links instead of files
- [Whisper](https://github.com/openai/whisper), for the transcript
- `opencv-python-headless`, for motion tracking

Everything runs on your own computer.

## Use

Say any of these to Claude:

- "Break this video down for me" + a link or file
- "Why does this ad work?"
- "Study this reel frame by frame, I want to make one like it"

You get a short answer in chat and a `BREAKDOWN.md` with the evidence beside it.

## Use the script on its own

```bash
python3 scripts/breakdown.py analyze film.mp4 --out study                    # measure everything
python3 scripts/breakdown.py zoom study --from 2.9 --to 3.6                  # every frame of one moment
python3 scripts/breakdown.py track study --at 3.5 --box 300,200,260,90 --from 3.1 --to 4.0   # one move and its ease
```

## What's inside

| Path | What it is |
|---|---|
| `SKILL.md` | The workflow |
| `references/what-to-look-for.md` | The questions to ask about each part of a film, with extras by type of video |
| `references/report-template.md` | The shape of the finished breakdown |
| `scripts/breakdown.py` | The measuring, zooming and tracking tool |

Study other people's work to learn the craft. Their footage, music, words and brand stay theirs.

## License

MIT
