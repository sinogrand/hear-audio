---
name: hear-audio
description: Give a text-only AI agent (e.g. Meta Muse, ChatGPT, Claude) "ears" for audio it cannot play. Use to evaluate or QA AI-generated songs, vocals and mixes without listening: measure loudness (LUFS, true peak, LRA), tempo estimate, section/dynamics arc, spectral balance, silence and clipping; render waveform and spectrogram PNGs; transcribe sung vocals with faster-whisper and diff them against a reference lyric sheet to catch wrong or mispronounced words (倒字); A/B compare two takes; assemble a three-layer acceptance review (L1 machine facts, L2 AI inference, L3 human sign-off) per references/music-review.md. Loudness is reported as measured and checked against a target only when the user or project specifies one - there is no universal loudness standard. Trigger when asked "how does this audio sound", when a music or video generation agent must judge its own output, or before publishing any track.
---

# hear-audio — give a non-listening agent ears

## What this skill does

An agent that cannot play audio can still "hear" a track through this pipeline:

| step | script | outputs |
| --- | --- | --- |
| 1. acoustic report | `scripts/hear.py` | `<stem>.report.md`, `<stem>.report.json`, waveform + spectrogram PNGs |
| 2. vocal transcription + lyric diff | `scripts/transcribe_lyrics.py` | `<stem>.transcript.json`, `<stem>.lrc`, `<stem>.alignment.md` |
| 3. A/B take comparison | `scripts/compare.py` | `compare.<A>_vs_<B>.md` |

Read the Markdown report, view the PNGs if you are multimodal, and reason from the numbers. The report includes rule-based "automatic notes" written for a non-listening reader.

## Requirements

- Python 3.9+ and `pip install -r requirements.txt` (numpy, matplotlib)
- `ffmpeg` on PATH, or set `FFMPEG_PATH` to the binary
- Optional (transcription only): `pip install faster-whisper`. Model weights download on first run; set `HF_HOME` to control the cache directory.

## Quick start

```bash
python scripts/hear.py song.mp3                    # reports in ./hear-report next to the audio
python scripts/hear.py take1.mp3 take2.mp3 --out reports/

python scripts/transcribe_lyrics.py song.mp3 --model small --lang zh --lyrics lyrics.txt
python scripts/compare.py takeA.mp3 takeB.mp3 --out reports/
```

All scripts print their output paths and exit non-zero on failure. `hear.py` is also importable: `import hear; m = hear.analyze(path, ffmpeg)`.

## How to read the report

| metric | reference (not a standard) | meaning |
| --- | --- | --- |
| integrated loudness | user/project target; else record as measured | Platforms commonly normalize toward about -14 LUFS, but target loudness is a per-project decision. Compare only against a specified target; never fail a track for deviating from -14. |
| true peak | ≤ -1.0 dBTP | above -1 risks inter-sample clipping after lossy encoding |
| loudness range (LRA) | 6–15 LU for ballads | < 4 LU = flat, verse/chorus contrast missing |
| crest factor | ≥ 8 dB | < 8 dB = drums/transients squashed |
| sections | 3+ for a full song | energy segments; a ballad should build (quiet verse → loud chorus → bridge drop) |
| spectral bands | sub < 18%, high 6–11k 2–25% | too much sub = muddy on phones; too little high = dull; too much = harsh |
| tempo estimate | trust ±2% | confidence < 0.15 means free rhythm or percussion-light; treat as half/double possible |

## Workflow: QA an AI-generated song

1. Run `hear.py` and read the report notes: loudness against the project target if one is defined (otherwise just record it), dynamics arc, spectral tilt, silence, clipping.
2. View the PNGs (waveform: clipping, dead gaps, fades; spectrogram: missing highs, hum lines, mono collapse).
3. Run `transcribe_lyrics.py --lyrics` to check the vocal actually sang the intended words. Chinese vocals need `--model small` or `medium` and `--lang zh`; `tiny/base` is unreliable for Chinese.
4. If there are alternate takes, run `compare.py` and choose by the numbers, then state that a human ear should confirm the aesthetic call.
5. Report findings with numbers and timestamps, not adjectives: "chorus +4.5 dB above verse", not "sounds better".

## Music review and three-layer acceptance

After the acoustic pass, write `music-review.md` following `references/music-review.md`. Keep evidence tiers explicit:

- L1 — machine facts: report.json values, PNGs, transcript, alignment — quote, don't interpret.
- L2 — AI inference: vocal clarity, lyric accuracy, vocal/instrument balance, verse-chorus contrast, arrangement layering, musical emotion — every claim cites L1 evidence and carries a confidence mark.
- L3 — human acceptance: the project owner's listening verdict — leave it pending until confirmed; never pre-fill it.

Never declare a track "high quality" from loudness numbers alone — no single metric is a quality verdict.

## Interpreting lyric alignment (倒字 detection)

`<stem>.alignment.md` lists character-level differences between the reference sheet and the ASR transcript, with approximate timestamps:

- `differs` — the vocal plausibly sang a different word (mispronunciation, wrong tone, or a homophone): flag it for human review.
- `missing in vocal` / `extra in vocal` — a word was skipped or an extra syllable was sung.
- The ASR itself can be wrong (especially `tiny` models): treat every row as a review pointer, not proof. Re-run with a larger model before concluding the singer erred.

## Limits

- Numbers cannot judge melody memorability, vocal timbre or emotional impact. Always end with: a human or audio-capable model must make the final aesthetic call.
- Loudness is descriptive: hitting -14 LUFS says nothing about musical quality; never present it as acceptance.
- Tempo and sections are energy-based estimates; sparse, rubato or heavily-compressed tracks may mislead.
- Analysis is mono @ 22.05 kHz internals — fine for level/structure/spectral checks, not for stereo imaging or codec artifacts.

## Files

- `scripts/hear.py` — analysis engine (decode, loudness, BPM, sections, spectrum, plots, report writers)
- `scripts/transcribe_lyrics.py` — faster-whisper transcription, LRC, lyric-sheet alignment
- `scripts/compare.py` — A/B objective comparison
- `references/report-schema.md` — JSON schema for every output file
- `references/music-review.md` — three-layer acceptance template (L1 facts / L2 inference / L3 human)
- `examples/` — a real generated report (JSON + Markdown + PNGs) and a lyric-alignment example
