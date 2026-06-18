# Tennis Video Clipper

Turn a long, fixed-camera tennis recording into a tidy library of short, auto-tagged
per-rally clips — then export them cleanly to your iPhone Photos.

## What it does

A single match recording is mostly dead time (walking, picking up balls, pauses
between points). This tool:

1. **Detects rallies** — pretrained computer-vision models (ball tracking, bounce,
   court, player detection) produce per-frame signals; a rules layer turns them into
   frame-accurate rally start/end boundaries. (CV owns *timing*.)
2. **Cuts clips** — ffmpeg cuts one short clip per rally, leaving the source untouched.
3. **Tags clips** — a vision LLM (Gemini video API) watches each short clip and tags
   shot type, outcome, and rally metadata. (LLM owns *understanding*.)
4. **Library + export** — browse, filter, re-tag, and adjust clips in-app; export in an
   iPhone-Photos-friendly format.

## Architecture

Client/server from day one. A Python backend does all processing and exposes an HTTP
API; a web UI (v1, **React + Vite + TypeScript**) and a future native iOS app are both
thin clients of that API.

```
Python backend (Mac now, swappable to cloud GPU)
  CV detection (local, free) -> rules -> rally boundaries
  ffmpeg -> short clips
  Gemini video API per clip -> tags + analysis
  -> HTTP API
         |
   web UI (v1)   iOS app (later -> saves to Photos)
```

## Scope

- **v1:** fixed-camera, full-court footage; backend + web UI.
- **Later:** messy/handheld footage, native iOS app, optional cloud GPU, trained
  detector.

See [docs/prd/PRD.md](./docs/prd/PRD.md) for the full product requirements.

## Status

Greenfield — PRD baselined. Next step is a spike to validate raw CV signal quality on
real footage before building the rules layer and UI.

## Open-source references

- [TennisProject](https://github.com/yastrebksv/TennisProject) — ball/bounce/court/player, pretrained
- [TrackNet](https://github.com/yastrebksv/TrackNet) — tennis ball tracking
- [TenniSet](https://github.com/HaydenFaulkner/Tennis) — MIT dataset, 5 matches, 746 labeled points
- [OnPoint](https://github.com/xl-hacker/OnPoint) — Swin3D rally classifier (train your own)
