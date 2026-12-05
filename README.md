# hear-audio

**English** | [简体中文](README.zh-CN.md)

Give a text-only AI agent **ears**. Point it at an audio file; get back a structured acoustic report any LLM can read, plus waveform and spectrogram images, optional vocal transcription, and a diff against your lyric sheet.

Built for cloud music/video agents (Meta Muse, ChatGPT, Claude, Codex, Qoder...) that produce or review audio but cannot play it.

## What you get

| output | content |
| --- | --- |
| `<stem>.report.md` / `.report.json` | loudness (LUFS / true peak / LRA), tempo estimate, energy sections, per-second dynamics arc, band balance, silence, clipping, rule-based notes |
| `<stem>.waveform.png` | waveform + loudness curve with section boundaries |
| `<stem>.spectrogram.png` | log-frequency spectrogram |
| `<stem>.transcript.json` / `.lrc` | sung-vocal transcription with timestamps (optional, faster-whisper) |
| `<stem>.alignment.md` | character-level diff vs a reference lyric sheet — catches wrong or mispronounced words (倒字) |
| `compare.<A>_vs_<B>.md` | A/B objective comparison of two takes |

See [`examples/`](examples/) for a real generated report.

## Install

```bash
pip install -r requirements.txt        # numpy, matplotlib
# ffmpeg must be on PATH (or set FFMPEG_PATH)
pip install faster-whisper             # optional, for transcription
```

## Use

```bash
python scripts/hear.py song.mp3
python scripts/transcribe_lyrics.py song.mp3 --model small --lang zh --lyrics lyrics.txt
python scripts/compare.py takeA.mp3 takeB.mp3 --out reports/
```

As an agent skill: this folder is a standard skill — `SKILL.md` describes when and how an agent should use it. Drop the folder into your agent's skills directory, or point the agent at this repo.

It also ships a three-layer acceptance format — L1 machine facts → L2 AI inference → L3 human sign-off — in [`references/music-review.md`](references/music-review.md).

## Limits

Objective measurements only. Melody, timbre and emotion still need a human ear. ASR differences are review pointers, not proof of a singing error.

## License

MIT
