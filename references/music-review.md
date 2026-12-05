# Music review — three-layer acceptance template

`music-review.md` is written by the reviewing AI (L2) after running the hear-audio scripts. It is **not a script output** and must never be presented as measurement. Its job: assemble the unified acceptance report for one audio deliverable, with evidence tiers kept strictly apart.

## The three layers

| layer | who | what | rules |
| --- | --- | --- | --- |
| L1 machine facts | hear-audio scripts | numbers, PNGs, transcripts, alignment diffs | citable and reproducible; quoted verbatim in the L1 section, never interpreted there |
| L2 AI inference | Muse / ChatGPT / Claude / any reviewing model | quality hypotheses tied to evidence | every claim cites its L1 evidence and carries a confidence mark; never issues a final verdict |
| L3 human acceptance | project owner | final listening verdict | required before "accepted" status; the AI must leave it pending, never pre-fill it |

## Hard rules

- Never use loudness (or any single metric) as a quality verdict.
- No target loudness unless the user/project specified one; otherwise report measured values only.
- If L3 is missing, status must be `pending human acceptance`.
- Emotional/aesthetic claims default to low confidence and must be traced to lyric, structure or arrangement evidence.

## Template

```markdown
# Music Review — <title> (<file>)

## 0. Status
- Review status: pending human acceptance | accepted | revision requested
- Target loudness: <specified value> | not specified (report as measured)

## 1. L1 — Machine measurements (hear-audio, facts only)
- file / duration:
- loudness: LUFS — / true peak — dBTP / LRA — LU
- sections: see report.json (n segments, table)
- spectral: sub —% / bass —% / mid —% / high —%; centroid — Hz
- silence: lead — s / trail — s; clipped samples: —
- transcription: n segments; alignment: n diff rows (see <stem>.alignment.md)
- images: <stem>.waveform.png, <stem>.spectrogram.png

## 2. L2 — AI music analysis (inference, evidence-linked)

| aspect | assessment | L1 evidence | confidence |
| --- | --- | --- | --- |
| vocal clarity 人声清晰度 | | centroid/bands/spectrogram + alignment | low/med/high |
| lyric accuracy 歌词准确性 | | alignment.md rows | |
| vocal/instrument balance 人声与伴奏平衡 | | LRA + band shares + spectrogram density | |
| verse/chorus energy contrast 主歌副歌对比 | | sections table + dynamics arc | |
| arrangement layering 编曲层次 | | sections + spectrogram over time | |
| musical emotion 音乐情绪 | | lyrics + structure (low confidence by default) | |

## 3. Points requiring human review
- <suspected issues, each with its evidence and timestamp>

## 4. L3 — Human acceptance (project owner only)
- listened on: <设备/环境>
- verdict: accept / revise / reject
- notes:
```

## Anti-patterns to reject

- "Loudness is -13.9 LUFS, so the song is release-ready." — loudness is not quality.
- "The spectrogram looks full, so the arrangement is rich." — inference without a confidence mark is not allowed.
- Filling section 4 on behalf of the owner, or marking status `accepted` without an L3 entry.
