# AutoReel v0.1 (Brutal Rules Edition)

This is a **minimal-intervention** pipeline that takes:

- a script
- a recorded VO (voiceover)
- word-level timestamps (so bold words hit on the spoken emphasis)
- optional b-roll clips

…and outputs a **"good to go"** MP4 with:

- VO starting at **0s**
- b-roll changes snapped to **beats** (pauses > 300ms)
- captions in **2 lines max**, with **only 1–2 anchor words bolded**

---

## What you get

After running, you’ll have:

- `out/final.mp4` (ready to post)
- `out/captions.ass` (caption file with timed bold hits)
- `out/timeline.json` (debug/exportable timeline info)
- `out/broll_prompts.json` (one motion-first prompt per semantic chunk)

---

## Folder layout

```
AutoReel-v0.1/
  auto_reel.py
  input/
    script.txt
    vo.wav
    vo_words.json
    broll/
      clip1.mp4
      clip2.mp4
    broll_manifest.json     (optional)
    music.wav               (optional)
  out/
```

---

## Prerequisites

### 1) Python
- Python **3.9+** (3.10+ recommended)

### 2) FFmpeg + FFprobe
You must have:
- `ffmpeg`
- `ffprobe`

Also: FFmpeg should include **libass** support (used to burn captions).

Check:

```bash
ffmpeg -version
ffprobe -version
```

If `ass=` filter fails, your ffmpeg build likely lacks libass.

---

## The only “hard” requirement: word timestamps

This system expects `input/vo_words.json` containing **word-level timestamps**.

### Recommended: WhisperX
WhisperX produces reliable word timestamps.

Example (conceptual):

```bash
# You install whisperx in your environment
pip install -U whisperx

# Run whisperx to get word timestamps
whisperx input/vo.wav --model large-v3 --output_dir input/
```

Then point/rename the resulting word-level JSON to:

- `input/vo_words.json`

### Format accepted
Either of these is fine:

1) WhisperX segments:

```json
{
  "segments": [
    {
      "words": [
        {"word": "AI", "start": 0.12, "end": 0.25},
        {"word": "won't", "start": 0.26, "end": 0.40}
      ]
    }
  ]
}
```

2) Flat list:

```json
[
  {"word": "AI", "start": 0.12, "end": 0.25},
  {"word": "won't", "start": 0.26, "end": 0.40}
]
```

---

## How to activate / run

From inside the `AutoReel-v0.1/` folder:

```bash
python3 auto_reel.py
```

If everything is present, it will generate:

- `out/final.mp4`

---

## How to control chunking (IMPORTANT)

This tool creates **one b-roll prompt per semantic chunk**.

### Best way (you control it)
In `input/script.txt`, separate chunks with either:

- blank lines, or
- a line containing `---`

Example:

```
AI won't replace you.

People using AI will.

---

So learn the tool.
```

If you don’t do that, it falls back to sentence splitting.

---

## Optional: b-roll manifest (smarter clip picking)

Create `input/broll_manifest.json` like:

```json
[
  {"src": "input/broll/clip1.mp4", "tags": ["abstract", "light", "transfer"]},
  {"src": "input/broll/clip2.mp4", "tags": ["paths", "diverge", "contrast"]}
]
```

If you skip this, it will pick clips deterministically (hash-based) from `input/broll/`.

---

## Tuning knobs (quick edits)

Inside `auto_reel.py`, the main knobs are:

- `DEFAULTS["pause_threshold"]` (beats)
- `DEFAULTS["min_clip"]` / `DEFAULTS["max_clip"]` (2–3s rule)
- Caption font / size in `build_ass(... font=..., font_size=...)`

---

## Known limitations (v0.1)

- Anchor selection is heuristic (no LLM). It’s intentionally conservative.
- Script-to-VO alignment is greedy; best results when transcription matches script closely.
- This outputs a final MP4. NLE timeline export (Premiere/Resolve/FCP) is a v0.2 feature.

---

## Quick troubleshooting

### “No b-roll found”
Put MP4 clips in:

- `input/broll/`

### “vo_words.json format not recognized”
Your JSON must contain `word`, `start`, `end` fields either in a flat list or under `segments[].words[]`.

### Captions not burning
Your ffmpeg build likely lacks libass. Install a full ffmpeg build that includes subtitle filters.
