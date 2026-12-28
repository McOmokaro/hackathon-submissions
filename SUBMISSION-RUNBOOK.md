# 🏁 SUBMISSION RUNBOOK — do this in the next 20 minutes

**Deadline: 08:59 WAT (07:59 UTC). The submission IS the published DEV post — nothing else to find, no form.**

---

## ENTRY 1 — SENTRY  (#sentrychallenge)

### Step 1 — Publish the post (2 min)
1. Open **dev.to** → **Create Post**
2. Paste the **body** of `FINAL-SENTRY-POST.md` (everything from `# I traced the smallest…` down)
3. **Title** (in the editor's title field): `I traced the smallest AI agent with Sentry. It crashed at step one. So I fixed it.`
4. **Tags** (editor's tags field): `devchallenge` `sentrychallenge` `ai` `observability`
5. Leave it **unpublished for a moment** — Step 2 first.

### Step 2 — Take the screenshots (10 min) — from YOUR Sentry account
Sign in at **sentry.io** (the account the traces went to: `miracleomokaro55@gmail.com`), org **polymorph-technologies-l**, project **sentry-mini**.
Open the Agent Tracing / **Conversations** view for that project (if the menu differs, search the project for `agent` or `conversations` — the data is there; the IDs below are exact and searchable).

| Shot | Where | What to capture |
|---|---|---|
| ① | Conversations list | all conversations visible (real_h1_v1 … fixed_v1) |
| ② | open **deep_v2** | the full 13-step trace waterfall |
| ③ | inside deep_v2 | expand **one step** — its `chat` + `execute_tool` children nested |
| ④ | click a `chat` span in deep_v2 | right panel: `gen_ai.conversation.id` + `mini.run.*` engine-physics attributes |
| ⑤ | open **real_h3_v1** | the **broken tool call** (error status) |
| ⑥a | open **real_h1_v1** | the **crash**: first chat span error (`model.context_window`) |
| ⑥b | open **fixed_v1** | the clean run: root span, `Submitted`, 13 spans |
| ⑦ | open **real_h5_v1** | three turns, ONE conversation |

### Step 3 — Arrange them (2 min)
In the draft, find the section **"## Traces and Screenshots"** — the lines marked **①②③④⑤⑥⑦** tell you the order.
Under each marker, paste its image (drag into the editor under that line, in order). Quick is fine — order is what matters.

### Step 4 — Publish
Hit **Publish**. Done — that's the submission.

*(Optional, 30 s: drag `gif-fix-run.gif` and `gif-live-traces.gif` into the post right after the video link — they play inline and make the Demo section unmissable.)*

---

## ENTRY 2 — PRESAGE  (#presagechallenge)

### Step 1 — Publish the post (2 min)
1. dev.to → **Create Post** → paste the body of `FINAL-PRESAGE-POST.md`
2. **Title:** `Stature — your webcam as a vitals mirror: a body-card companion built on Presage SmartSpectra`
3. **Tags:** `presagechallenge` `devchallenge` `javascript` `privacy`
4. *(Optional, 30 s: drag `gif-stature.gif` right under the video line — plays inline.)*
5. **Publish.**

**Screenshots for this one are optional** — the repo README already plays the demo GIF. If you want two stills: use `01-consent.png` + the BodyCard from the repo `assets/`.

---

## What's already live (verified, HTTP 200 — no action needed)

- Fork repo: **github.com/McOmokaro/mini-swe-agent-fixed** — README **plays both GIFs inline** + full 88 s video linked; CI green (674/0)
- Full video: `docs/demo-walkthrough.mp4` (2.4 MB)
- Stature repo: **github.com/McOmokaro/stature** — README **plays the demo GIF inline** + full video linked
- Full video: `assets/demo.mp4` (1.3 MB)

## After you publish
Send me the two post URLs — I'll run the **final external preflight against the live posts** (fresh inputs → real run) and confirm the red cards are green.
