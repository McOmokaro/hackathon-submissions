<!--
PUBLISHING METADATA (DEV editor — not post body):
title: Stature — your webcam as a vitals mirror: a body-card companion built on Presage SmartSpectra
tags: presagechallenge, devchallenge, javascript, privacy
cover: (optional) the BodyCard screen (assets in the repo)
NOTE: add the tagged challenge line + keep #presagechallenge in the intro (done below).
-->

# Stature — your webcam as a vitals mirror: a body-card companion built on Presage SmartSpectra

*My submission for the **Presage SmartSpectra Challenge** (#presagechallenge). Solo build. Repo: [github.com/McOmokaro/stature](https://github.com/McOmokaro/stature) — public, MIT.*

**▶ Watch the demo (keyless simulator walkthrough — 1 min):** [assets/demo.mp4](https://github.com/McOmokaro/stature/blob/main/assets/demo.mp4)

![stature demo — consent, capture, BodyCard](https://raw.githubusercontent.com/McOmokaro/hackathon-submissions/main/gif-stature.gif)

![the consent gate — nothing starts before it](https://raw.githubusercontent.com/McOmokaro/hackathon-submissions/main/stature-consent.png)

![front shot captured — pose detected, landmarks live](https://raw.githubusercontent.com/McOmokaro/hackathon-submissions/main/stature-detected.png)

## What it is

**Stature** is a desktop app that turns your webcam into a *vitals mirror*. You sit down, consent, calibrate, and a few seconds later you're holding a **BodyCard** — your live readings (pulse, breathing) with your body's own image, cards you can keep or share. One primary action, one satisfying result.

It's not a dashboard, and it's not a clinic. It's a small, private moment with your own biology: *look at the mirror, breathe, see yourself.*

## How the SmartSpectra SDK does the hard part

The readings come from the **Presage SmartSpectra SDK** — contactless vitals from an ordinary camera. The app's job is everything around it:

- **Wiring:** the SDK runs in the app's main process; the renderer receives live measurement streams and renders the BodyCard in real time.
- **Graceful states:** consent → calibration → guided two-shot capture (front, then side) → BodyCard. Each phase is its own screen with its own status; the SDK's live signal drives progress, so the app always tells you what it's waiting for.
- **A keyless path:** without an API key the app runs a **clearly-labeled Simulator** (visual walkthrough, deterministic readings) so anyone can try the whole flow offline — and with a key in `.env`, the same flow goes live.
- **BodyCard:** measurements + vitals composed into something shareable — the point of the tool.

## What I built, in app terms

| Piece | Status |
|---|---|
| SmartSpectra SDK wiring (main + renderer; live + labeled Simulator) | ✅ |
| Consent gate + on-device processing disclosure, SDK telemetry switched off | ✅ |
| Guided two-shot capture flow (front / side) with calibration | ✅ |
| BodyCard result screen (measurements + vitals, share/export) | ✅ |
| Tests (22 offline) + reproducible build | ✅ |

## Under the hood

- **Electron app, two worlds:** the SmartSpectra SDK and session state live in the **main process**; the renderer only ever receives measurement streams and draws them — the camera path and the UI can't wander into each other.
- **Pure signal math:** the measurement pipeline (reference scaling from the A4 sheet, range + confidence computation, unit handling) is its own pure module with **22 offline unit tests** — no hardware needed to keep it honest.
- **Deterministic Simulator:** the keyless mode isn't a fake screen; it drives the *same* app flow with a deterministic signal source, clearly labeled in the UI at all times — which is how the demo video and this post can be fully reproducible by anyone.
- **Confidence, not false precision:** every measurement is a range with a confidence chip; the app deliberately refuses to display a single "exact" number it can't stand behind. Weight is only ever entered by the user, never estimated from a photo.

## Consent & Data Handling

This part is not a footnote; it's the design:

- **Consent first.** Nothing starts until you explicitly consent, and the consent screen explains what the camera is used for. No consent, no capture.
- **On-device processing.** Frames are processed **on-device by the SmartSpectra SDK**. The app does not store, upload, or share your camera frames — nothing leaves your machine.
- **Telemetry off.** The build ships with the SDK's aggregate telemetry **switched off** (`enableTelemetry: false`).
- **Key hygiene.** The API key lives only in a local `.env` file — never in the repository, never in the app bundle.
- **Your stop button.** You can end capture at any time; no footage is retained by the app.
- **Not a medical device.** Stature is a wellness/self-reflection tool. It **does not diagnose, treat, or monitor any health condition**, and it makes no medical claims. It also refuses to guess: weight, for instance, is only ever *entered*, never estimated. The readings are signals to notice, not results to trust medically.

## The journey (why this shape)

Most vitals demos start with a graph. I started with the **consent screen** — literally: the first commit drew that screen and nothing worked behind it. Everything else grew around the promise that screen makes.

- **The simulator came before the live path.** A keyless, deterministic walkthrough meant every screen, every transition and every edge case could be built and tested before a single real reading was ever taken. When the SDK went in, it slotted into a machine that already worked — that's why the live and simulated paths share one flow.
- **Ranges beat precision.** Early builds wanted single exact numbers. The honesty gate won: every measurement is a range with a confidence chip, and the app refuses to display precision it can't defend.
- **One action, one payoff.** Share the card. No dashboards, no settings maze — the whole product funnels into a moment you'd actually want to show someone.

## Try it

```bash
git clone https://github.com/McOmokaro/stature
cd stature
npm install
npm start        # runs the keyless Simulator — full flow, no API key
# optional: cp .env.example .env and add your SmartSpectra API key for live readings
```

Repo and docs: **[github.com/McOmokaro/stature](https://github.com/McOmokaro/stature)**

## Why I built it this way

Vitals apps usually ask for a lot and give you a graph. Stature asks for a **moment**: one consent screen you can actually read, one calibration you can feel, one card that looks like *you*. The hard privacy questions (frames, telemetry, keys, retention) are answered by construction, so the experience can stay soft.

**What's next:** more readings as the SDK exposes them, a companion "trend card" that compares today's readings with last week's — and always on-device.

*Built solo for the Presage SmartSpectra Challenge (December 2026). The demo video and the interactive simulator are both keyless — try the flow without giving up anything.*
