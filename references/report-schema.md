# Output schemas

All paths are written next to the input audio unless `--out` is given.

## `<stem>.report.json` — from `scripts/hear.py`

```jsonc
{
  "file": "D:\\abs\\path\\song.mp3",
  "basic": {
    "duration_s": 32.0,
    "peak_dbfs": -1.4,            // max |sample| in dBFS
    "rms_dbfs": -21.2,            // whole-file RMS
    "crest_factor_db": 19.9,      // peak - RMS; < 8 dB = over-compressed
    "clipped_samples": 0          // samples with |x| >= 0.9995
  },
  "loudness": {
    "lufs_integrated": -23.0,     // EBU R128 integrated loudness (ffmpeg loudnorm)
    "true_peak_dbtp": -1.3,
    "lra_lu": 6.6,                // loudness range in LU
    "loudness_thresh_lufs": -33.4
  },
  "silence": {
    "leading_silence_s": 0.0,     // < -50 dBFS at 50 ms resolution
    "trailing_silence_s": 0.0
  },
  "rhythm": {
    "bpm": 123.0,                 // onset-envelope autocorrelation estimate
    "confidence": 0.64            // 0..1; < 0.15 = unreliable
  },
  "spectrum": {
    "bands": {                    // share of total energy, sums to ~1
      "sub_20_60": 0.377,
      "bass_60_250": 0.5,
      "lowmid_250_500": 0.06,
      "mid_500_2k": 0.04,
      "highmid_2k_6k": 0.007,
      "high_6k_11k": 0.016
    },
    "spectral_centroid_hz": 349.1
  },
  "loudness_curve": [-24.9, -25.1, "..."],   // per-second RMS dBFS
  "structure": {
    "sections": [                 // energy segments; 2.5 dB merge, max 16
      { "index": 1, "start_s": 0.0, "end_s": 16.0, "mean_rms_dbfs": -24.9 },
      { "index": 2, "start_s": 16.0, "end_s": 32.0, "mean_rms_dbfs": -19.3 }
    ]
  },
  "notes": ["rule-based plain-language observations for a non-listening reader"]
}
```

Nulls: any loudness or rhythm field can be `null` when measurement fails (e.g. silent file, ffmpeg without loudnorm).

## `<stem>.transcript.json` — from `scripts/transcribe_lyrics.py`

```jsonc
{
  "audio": "D:\\abs\\path\\song.mp3",
  "model": "small",
  "language": "zh",                 // detected or forced
  "segments": [
    { "start": 0.0, "end": 5.9, "text": "transcribed words" }
  ]
}
```

`<stem>.lrc` is the same segments as `[mm:ss.xx]text` lines.

## `<stem>.alignment.md` — only with `--lyrics`

Character-level diff (difflib) between the normalized reference sheet and the normalized ASR transcript. Normalization: strip `[tags]`, parenthetical notes, punctuation, whitespace, case.

| ~time | kind | reference | heard |
| --- | --- | --- | --- |
| 5.9s | differs | n | l |
| 5.9s | missing in vocal | a | - |
| 5.9s | extra in vocal | - | g |

- `differs` — reference and transcript disagree at this character (possible mispronunciation / wrong word).
- `missing in vocal` — in the sheet, absent from the transcript.
- `extra in vocal` — in the transcript, absent from the sheet.
- `~time` is approximate: ASR segment start mapped to the character offset.
- ASR errors are possible; rows are review pointers, not proof.

## `compare.<A>_vs_<B>.md` — from `scripts/compare.py`

One table comparing duration, loudness, true peak, LRA, crest, BPM, section count, spectral centroid, high/sub band share and clipped samples for A and B, followed by both files' automatic notes.
