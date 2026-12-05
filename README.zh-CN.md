# hear-audio

[English](README.md) | **简体中文**

给"听不见声音"的 AI 装上一双耳朵。把音频交给它，拿回一份任何大模型都能读懂的声学报告——外加波形图与声谱图、可选的人声转录，以及与歌词本的逐字对比。

为 Meta Muse、ChatGPT、Claude、Codex、Qoder 这类能生成、能审片却无法播放音频的云端音乐/视频代理而建。

## 你会得到什么

| 输出 | 内容 |
| --- | --- |
| `<stem>.report.md` / `.report.json` | 响度（LUFS / 真峰 / LRA）、速度估计、能量段落、逐秒动态曲线、频段平衡、静音、削波、规则化诊断注释 |
| `<stem>.waveform.png` | 波形 + 响度曲线 + 段落分界线 |
| `<stem>.spectrogram.png` | 对数频率声谱图 |
| `<stem>.transcript.json` / `.lrc` | 演唱人声转录与时间轴（可选，faster-whisper） |
| `<stem>.alignment.md` | 与歌词本的逐字差异——抓"倒字"、唱错词 |
| `compare.<A>_vs_<B>.md` | 两个 take 的 A/B 客观对比 |

真实生成的示例见 [`examples/`](examples/)。

## 安装

```bash
pip install -r requirements.txt        # numpy、matplotlib
# ffmpeg 需在 PATH 中（或设置 FFMPEG_PATH）
pip install faster-whisper             # 可选，转录功能需要
```

## 使用

```bash
python scripts/hear.py song.mp3
python scripts/transcribe_lyrics.py song.mp3 --model small --lang zh --lyrics lyrics.txt
python scripts/compare.py takeA.mp3 takeB.mp3 --out reports/
```

作为代理技能：本目录是一个标准 skill，`SKILL.md` 说明了何时以及如何调用它。把文件夹放进代理的 skills 目录，或直接让代理读取本仓库。

另附三层证据验收规范——L1 机器测量 → L2 AI 推断 → L3 人工听感，见 [`references/music-review.md`](references/music-review.md)。

## 局限

只有客观测量。旋律、音色与情感仍需人耳。ASR 差异只是排查线索，不是演唱错误的证据。

## 许可证

MIT
