# Hermes AI Video Editor — Portfolio Showcase

An AI-native video editor that turns raw Arabic/English code-switched recordings into polished vertical Shorts (`9:16`, `4:5`, `1:1`). Built for creators, agencies, and brands that need consistent, publish-ready social video without a manual editing cycle.

> This repository is a portfolio and product-evaluation showcase, not a source-code release. See [LICENSE](LICENSE) for terms.

## The Value

Long recordings rarely translate well to vertical feeds. Hermes AI Video Editor handles the full distance between a raw talking-head recording and a finished Short: it listens in the speaker's actual dialect, finds the moments worth keeping, follows the speaker inside a vertical frame, renders native-looking bilingual captions, and delivers a loudness-normalized export — ready to publish.

The result is a repeatable production workflow for Arabic-first creators who mix English technical terms and want the captions to read naturally in both languages.

## Core Capabilities

- **Hybrid cloud GPU transcription** — speech recognition tuned for Egyptian, Levantine, and Gulf Arabic mixed with English technical terms, with word-level timing.
- **Automated dead-air removal** — pacing cleanup that removes awkward silence while preserving the speaker's rhythm.
- **Smoothed face-tracked reframing** — dynamic vertical crops at `9:16`, `4:5`, or `1:1` that keep the speaker in frame without jitter.
- **Bilingual CapCut-style captions** — right-to-left Arabic shaping combined with natural left-to-right English phrases, with active-word emphasis.
- **Single-pass delivery** — captions burned in and audio normalized to `-14 LUFS` in one render, producing a platform-ready file.

## High-Level Architecture

The workflow is hybrid: recognition runs on a cloud GPU, while all editing and rendering stay on the local machine. Source media is never modified.

- **Raw recording** → Arabic/English code-switched source video
- **Cloud GPU Whisper Worker** → dialect-aware transcription with word-level timestamps
- **Editorial Cut** → highlight selection and dead-air removal
- **Face-Tracked Reframe** → smoothed vertical crop at `9:16` / `4:5` / `1:1`
- **Bilingual ASS Engine** → RTL Arabic + LTR English caption styling
- **Single-Pass FFmpeg Render** → caption burn and loudness normalization in one export
- **Delivered Short** → verified vertical video with audio

```mermaid
flowchart LR
  A[Raw recording] --> B[Cloud GPU transcription]
  B --> C[Editorial cut]
  C --> D[Face-tracked reframe]
  D --> E[Bilingual captions]
  E --> F[Single-pass render]
  F --> G[Vertical Short]
```

## Demo & Sample Output

| Asset | What it shows |
|---|---|
| [Automated Pipeline Render Preview](demo/synthetic_e2e_sample.mp4) | Generated `1080x1920` H.264/AAC render preview from the automated pipeline |
| [Bilingual RTL/LTR Subtitle Sample](demo/sample_captions_preview.ass) | Safe mock subtitle sample with Arabic (RTL) and English (LTR) styling |
| Before / after comparison — `(Coming Soon)` | Side-by-side raw recording vs. edited vertical output |
| 60-second live terminal run — `(Coming Soon)` | Screen recording of a full agent execution, from raw clip to export |

<video src="demo/synthetic_e2e_sample.mp4" controls width="640"></video>

Demo media is added before publication; see [demo/README.md](demo/README.md) for the asset checklist.

## Commercial Licensing & Access

**License Type:** Non-Exclusive Single-User Commercial License. You may use the processed output for client work and personal videos. Reselling, sharing, sublicensing, or redistributing the source files, prompts, or implementation materials is strictly prohibited.

**Refund Policy:** This is a digital source-code delivery. All sales are final once the files have been downloaded.

**Concierge Demo Offer:** Serious buyers can send a 30-second raw test clip and receive a processed sample output before purchase. Use the contact channel below to arrange it.

**Contact & Purchase**

- Portfolio: [marcus-karam.vercel.app](https://marcus-karam.vercel.app/)
- Marketplace listing and direct inquiries: available through the contact page at https://marcus-karam.vercel.app/
