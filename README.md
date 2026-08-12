# Gemini and Veo Watermark Remover

> Remove the Gemini and Veo "spark" watermark from 16:9 video with no visible trace. LaMa machine-learning inpainting plus inverse alpha compositing rebuild what sits behind the mark, frame by frame, preserving scene detail, motion and audio.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![AI Inpainting](https://img.shields.io/badge/Engine-LaMa_Inpainting-orange?style=for-the-badge)](#how-it-works)
[![Verified](https://img.shields.io/badge/Tested_On-Real_Veo_Clips-success?style=for-the-badge)](#)

## What it does

Naive watermark removal blurs a rectangle over the mark, which is obvious the moment anything moves behind it. This tool reconstructs the actual content underneath.

It auto-detects the watermark position, then removes it per frame using two complementary techniques, verified on real Veo clips at 1280x720 and 1920x1080.

## How it works

| Technique | When it is used | What it does |
|---|---|---|
| **LaMa ML inpainting** | Static or structural scenes | Rebuilds real structure crossing the mark, for example a pen or an edge, and reconnects it on every frame |
| **Inverse alpha compositing** | Known watermark alpha | Mathematically undoes the blend, recovering the original pixels rather than guessing them |

Audio is passed through untouched.

## Two ways to use it

### 1. `skill/` for best quality

A self-contained agent skill with `SKILL.md`, scripts, examples and the spark template. This is the traceless path and the one to use for final output.

```bash
cd skill
pip install -r requirements.txt
```

See [`skill/SKILL.md`](skill/SKILL.md) for the full command reference.

### 2. `standalone-tool/` for a quick pass

A simpler self-contained tool when you want a fast result without setting up the skill.

## Requirements

- Python 3.10 or newer
- ffmpeg on your PATH
- 16:9 source video (1280x720 or 1920x1080 verified)

## Scope and ethics

This removes the **visible branding mark** only, for content you own or have the right to edit.

It deliberately does **not** target invisible provenance signals such as SynthID, which are left completely intact. Those exist so AI-generated media stays identifiable, and stripping them is not a goal of this project.

## Tech stack

Python, LaMa inpainting, OpenCV, NumPy, ffmpeg.

## Contributing

Issues and pull requests are welcome. Include the source resolution and a sample frame when reporting a detection failure.

## License

See the repository license file.

## Author

**Anubhav Chaturvedi**, founder of [NetHyTech](https://www.youtube.com/@NetHyTech), a developer community of 30,000+ members.

[![YouTube](https://img.shields.io/badge/YouTube-NetHyTech-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@NetHyTech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anubhav-chaturvedi-/)

If this project saved you time, a star on the repo helps other people find it.
