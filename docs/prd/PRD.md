# PRD — Tennis Video Clipper

> Status: Draft / ready-for-build
> Owner: alexquzh
> Last updated: 2026-06-17

## Problem Statement

I record my tennis matches on a fixed camera that captures the whole court. A single
recording is a long, continuous video (often 30 minutes or more) in which the actual
rallies — the parts I care about — are a minority of the runtime. The rest is dead
time: walking back to the baseline, picking up balls, toweling off, pauses between
points and games.

Today, getting from "one long video" to "a tidy set of short rally clips I can
study and share" is entirely manual and painfully slow. I have to scrub through the
whole video, find where each rally begins and ends, cut it, and then somehow keep
track of what each clip contains (was that a forehand winner? a double fault?). Doing
this by hand for a full match is tedious enough that I mostly don't bother, so the
footage just sits there unused.

I also want to get the good clips onto my iPhone easily so I can review them on the
go and share them, and the manual export/transfer dance makes that worse.

## Solution

A **Tennis Video Clipper**: a tool that ingests a long fixed-camera tennis video,
automatically finds each rally's start and end, cuts the video into one short clip
per rally, and auto-tags each clip (shot type, outcome, rally metadata). I can then
browse all clips in an in-app library, correct/adjust boundaries and tags, and export
the clips in a way that lands cleanly in my iPhone Photos library.

Two engines cooperate, each doing what it is best at:

- **Computer vision owns timing.** Pretrained tennis models (ball tracking, bounce
  detection, court keypoints, player detection — from the open-source TennisProject /
  TrackNet ecosystem) run locally and produce per-frame signals. A rules layer turns
  those signals into frame-accurate rally start/end boundaries. This is free per use
  and accurate on fixed-camera footage.
- **An LLM owns understanding.** After clips are cut, each short clip is sent to a
  vision-capable LLM (Gemini video API) which returns tags and analysis. Short clips
  sidestep the LLM's weakness at fine-grained boundary timing on long video, and play
  to its strength: describing what happened in a short segment.

The system is built as a **Python backend with a clean HTTP API**, used first by a
**web UI** and later by a **native iOS app** (the end goal) as a second client of the
same API. Heavy CV processing runs on the Mac initially, with the processing step kept
swappable to a cloud GPU later.

## User Stories

### Ingest & processing

1. As a tennis player, I want to import a long match video into the tool, so that I can turn it into usable clips.
2. As a user, I want the tool to accept common phone/camera video formats and resolutions, so that I don't have to convert footage first.
3. As a user, I want the tool to automatically detect each rally's start and end, so that I don't have to scrub through dead time manually.
4. As a user, I want the tool to ignore walking, ball-picking, and between-point pauses, so that my clips contain actual play.
5. As a user, I want to see processing progress on a long video, so that I know it's working and roughly how long it will take.
6. As a user, I want processing to run locally without per-use cost for the detection step, so that I can process many matches cheaply.
7. As a user, I want the tool to handle a one-hour video without crashing or running out of memory, so that I can process a full match in one go.
8. As a user, I want to re-run detection with adjusted sensitivity if the first pass over- or under-segments, so that I can tune results to my footage.

### Cutting

9. As a user, I want each detected rally cut into its own short clip, so that I can review rallies individually.
10. As a user, I want a small configurable padding (lead-in/lead-out) around each rally, so that clips don't start or end too abruptly.
11. As a user, I want clip cutting to preserve original video quality, so that clips are good enough to study technique.
12. As a user, I want the original long video left untouched, so that I never lose my source footage.

### Tagging & analysis

13. As a user, I want each clip auto-tagged with the shot type (forehand, backhand, serve, volley, smash, slice), so that I can find clips by stroke.
14. As a user, I want each clip auto-tagged with an outcome (winner, fault, double-fault, error, let, in-play), so that I can study how points ended.
15. As a user, I want rally metadata captured (rally length in shots, duration, which player, serve vs. return side), so that I can filter and analyze patterns.
16. As a user, I want to add my own free-form tags and notes to any clip, so that I can capture things the automatic tags miss.
17. As a user, I want to correct any auto-generated tag, so that my library stays accurate.
18. As a user, I want to understand (at least roughly) why a clip got a tag, so that I can trust or override it.

### Library & review

19. As a user, I want all clips from a match collected in an in-app library, so that I can browse them in one place.
20. As a user, I want to play any clip inside the app, so that I can review it without exporting first.
21. As a user, I want to filter and search clips by tag (e.g. "all serves that were faults"), so that I can quickly find what I want.
22. As a user, I want to adjust a clip's start/end boundaries after auto-detection, so that I can fix any rally the detector got slightly wrong.
23. As a user, I want to merge two clips or split one clip, so that I can fix detection errors where a rally was split or two rallies were joined.
24. As a user, I want to delete clips I don't care about, so that my library stays focused.
25. As a user, I want clips grouped by match/source video, so that I can keep different sessions separate.

### Export

26. As a user, I want to export selected clips as standard video files, so that I can use them anywhere.
27. As a user, I want exported clips to be in a format and container that saves cleanly to the iPhone Photos library, so that I can review them on my phone.
28. As a user, I want to export a batch of clips at once (e.g. all clips matching a filter), so that I don't export one at a time.
29. As a user, I want exported filenames to reflect tags/metadata, so that I can identify clips outside the app.

### Platform / future

30. As a user, I want to use the tool from a web browser initially, so that I can start using it quickly.
31. As a developer, I want the web UI and a future iOS app to share one backend API, so that building the iOS app doesn't mean rewriting the core.
32. As a user, I want a future native iOS app that saves clips directly to Photos, so that export is effortless.
33. As a developer, I want the CV processing step to be swappable to a cloud GPU later, so that I can speed up long videos without rebuilding the app.
34. As a developer, I want the detection engine to be swappable, so that I can later add LLM-proposed boundaries for messy handheld footage without rewriting the rest of the app.

## Implementation Decisions

### Architecture

- **Client/server split from day one.** A Python backend does all heavy lifting
  (CV detection, cutting, LLM tagging) and exposes an HTTP API. The web UI (v1) and
  the future iOS app are both thin clients of this API. This is the central decision
  that prevents rework when moving to iOS.
- **Three internal stages**, each independently testable: (1) Detection — signals →
  rally boundaries; (2) Cutting — boundaries → clip files; (3) Tagging — clip → tags.
- **Persistence:** a project/library store holding source-video records, clip records
  (boundaries, source reference), tags, and notes. Clips are addressable and
  re-taggable; boundaries are editable post-detection.
- **Web UI stack:** **React + Vite + TypeScript**, built as a single-page app that is
  a thin client of the Python API. No Next.js/SSR — a Node server would duplicate the
  Python backend for no benefit in a single-user tool. TypeScript is used so the API
  contract is typed and shared cleanly with the future iOS client.

### Detection engine (CV owns timing)

- Use **pretrained models from the TennisProject / TrackNet ecosystem** (ball
  tracking, bounce detection, 14-point court detection, player detection). No model
  training in v1 — weights are downloaded.
- A **rules layer** consumes per-frame signals and emits rally start/end. Working
  heuristics: rally is "in-play" when the ball is being tracked in motion with bounces
  occurring and players positioned for play; rally ends when ball motion stops / ball
  rolls / players begin walking. Fault handling: a serve impact followed by an
  out/net trajectory with no continued rally is treated as a fault, and the detector
  continues waiting for the second serve.
- The rules layer is the **one genuinely new piece of logic** and is expected to need
  a tuning loop against real footage. It is isolated behind its own interface so it
  can be tuned (and later swapped for an LLM-proposed-boundary engine) without
  touching cutting/tagging.
- Input normalization: footage is resized/normalized to what the pretrained models
  expect (~1280×720) before inference.

### Cutting

- Use **ffmpeg** for cutting. Source video is never modified.
- Configurable lead-in/lead-out padding around each detected boundary.
- Clips encoded in an iPhone-Photos-friendly format (H.264/HEVC in MP4/MOV) so export
  doesn't require re-encoding later.

### Tagging engine (LLM owns understanding)

- Each short clip is sent to the **Gemini video API**; the model returns shot type,
  outcome, and rally metadata, plus a short rationale.
- The LLM is accessed **behind a tagging interface** so the provider/model can change
  and so responses can be stubbed in tests.
- Tag output is **normalized against a controlled vocabulary** (the fixed shot-type
  and outcome lists) before storage; free-form tags/notes are stored separately and
  are unconstrained.
- Tagging operates only on already-cut short clips — never on the full-length video —
  which keeps cost low and avoids the LLM's 1-fps long-video boundary weakness.

### API contract (stable surface for both clients)

- Endpoints cover: create/import a source video; trigger processing and poll
  progress; list clips for a source; get/play a clip; edit clip boundaries; split/
  merge/delete clips; get/set tags and notes; trigger export (single and batch).
- This contract is treated as the stable seam between backend and any front-end, since
  the iOS app will depend on it later.

### Out-of-scope engines (deferred, not designed out)

- Audio-based boundary detection and a trained dedicated detector (e.g. the OnPoint
  Swin3D approach, trainable on the open MIT-licensed TenniSet dataset) are explicitly
  deferred but the swappable-engine boundary leaves room for them.

## Testing Decisions

Good tests here assert **external behavior at stable seams**, not the internals of
third-party models or implementation details. We do **not** unit-test the pretrained
model weights — they are external and already trained; we test our glue, rules, and
contracts.

- **Seam 1 — Detection (signals → boundaries).** Test the rules layer with **recorded
  fixture signals** (ball positions, bounces, court keypoints, player positions) as
  input, asserting the rally start/end boundaries that come out. This is the highest
  and most valuable seam: it lets us tune rally logic and add regression cases for
  real-footage mistakes **without** re-running the slow CV models. Fault/second-serve
  handling gets explicit cases here.
- **Seam 2 — Tagging (clip → tags).** Test the tagging module against a **stubbed LLM
  client** behind the tagging interface, asserting that model responses are parsed and
  normalized correctly into the controlled vocabulary (including malformed/ambiguous
  responses and unknown labels). No real API calls in tests.
- **Seam 3 — API contract (end-to-end).** Test the HTTP endpoints with a **small
  fixture video**, asserting the request/response contract the clients depend on
  (import → process → list clips → edit boundary → tag → export). This protects the
  contract the future iOS app will rely on.

Modules tested: the rules/detection layer, the tagging normalization layer, and the
API layer. The cutting layer is exercised through the API end-to-end test (clip files
are produced and are playable) rather than via separate unit tests of ffmpeg.

Prior art: none yet (greenfield). These seams establish the testing conventions for
the project.

## Out of Scope

- **Messy / handheld / broadcast footage** (the multi-angle, panning, zooming case).
  v1 targets fixed-camera, full-court footage only. The swappable detection engine
  leaves room for this later.
- **Native iOS app.** The end goal, but v1 ships backend + web UI. iOS is a later
  second client of the same API.
- **Training a custom detection model** (OnPoint/Swin3D, audio classifier). Deferred;
  v1 uses pretrained models + a rules layer only.
- **Audio-based detection** as a v1 engine.
- **Direct write to the iPhone Photos library.** v1 produces Photos-friendly files;
  effortless direct-to-Photos saving waits for the native iOS app.
- **Cloud GPU processing.** v1 runs CV locally on the Mac; the step is kept swappable
  but cloud offload is not built in v1.
- **Multi-user accounts, sharing, hosting as a product.** v1 is a single-user tool.
- **Scoreboard/score tracking, match statistics dashboards.** Beyond per-clip tags
  and rally metadata.

## Further Notes

**Honest risk flags carried from design:**

- No off-the-shelf "tennis rally cutter" exists. v1's value comes from *composing*
  mature pretrained models (TennisProject/TrackNet) with a new rules layer. The
  composition is days-not-months work *because* the hard ML is already trained, but
  the rules layer will need a real-footage tuning loop.
- TennisProject expects ~1280×720; phone footage will likely need a resize step.
- Gemini tagging accuracy on *my specific* strokes is unproven until tested on real
  clips — cheap to validate early, and worth a spike before committing to the full
  tagging UX.
- Local CV on Apple Silicon will be slow-ish on a full hour. Acceptable for v1; the
  reason the processing step is kept swappable to a cloud GPU.

**Suggested first step after this PRD:** a small spike running TennisProject on one
real match video to gauge raw signal quality before building the full rules layer and
UI.

**Key open-source references:**
- TennisProject (ball/bounce/court/player, pretrained) — https://github.com/yastrebksv/TennisProject
- TrackNet (ball tracking) — https://github.com/yastrebksv/TrackNet
- TenniSet dataset (MIT, 5 matches, 746 labeled points) — https://github.com/HaydenFaulkner/Tennis
- OnPoint (Swin3D rally classifier, train-your-own) — https://github.com/xl-hacker/OnPoint
