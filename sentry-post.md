<!--
PUBLISHING METADATA (DEV editor — not post body):
title: I traced the smallest AI agent with Sentry. It crashed at step one. So I fixed it.
tags: devchallenge, sentrychallenge, ai, observability
cover: upload `cover-title.png` (in github.com/McOmokaro/hackathon-submissions) into the DEV cover slot — drag it in
-->

# I traced the smallest AI agent with Sentry. It crashed at step one. So I fixed it.

*This is my submission for the [Sentry Agent Tracing Challenge](https://dev.to/challenges/sentry-2026-12-02) (#sentrychallenge). All traces are real and live in my Sentry project; every number below is verified by the Sentry CLI. Nothing simulated is presented as real.*

**TL;DR**
- I traced [`mini-swe-agent`](https://github.com/SWE-agent/mini-swe-agent) — "the 100-line AI agent" from the SWE-agent team (Princeton/Stanford, MIT) — **unmodified, from the outside**, across a 5-lane matrix and two deep dives.
- Sentry showed me where every millisecond and every token went: **99.6% of the agent's life is spent thinking, 0.4% doing** — 35.1 seconds of model time vs 148 milliseconds of commands on the deep run.
- The traces exposed **two defects that kill real runs** on models outside LiteLLM's registry — including the crash of **every run at step one**.
- So I fixed them **inside the harness** — not by replacing it — and published the fork with tests: **[github.com/McOmokaro/mini-swe-agent-traced](https://github.com/McOmokaro/mini-swe-agent-traced)**
- Before/after states are both in Sentry. The tracer is unchanged between them.

---

## What I Built

**The subject:** `mini-swe-agent` — the smallest real AI agent harness anyone ships. A language model alone cannot do anything: it turns text into text — no hands, no eyes, no memory between calls. A **harness** is the machine around the engine: it hands over a task, reads the model's answer, believes it literally (if the model says `ls -la`, it *runs* `ls -la`), shows the result back, and loops until the model says "done."

| Part | Job | Size |
|---|---|---|
| the agent | ask → parse → act → observe, repeat | ~100 lines |
| the environment | the hands: executes bash, captures output + exit codes | ~90 lines |
| the model adapter | the plug: any LLM via LiteLLM | ~150 lines |
| the runner | ignition | ~40 lines |

It scores **>74% on SWE-bench Verified** — the industry's standard exam for fixing real GitHub issues — with a body this small. A bicycle, not a cathedral, and it wins races. **That's why it's the right subject:** when you want to see a machine's physics, you don't start with the cathedral. At 100 lines, every mechanism big agents have — planning, tool calls, failure, retry, multi-turn — is present, and **nothing can hide.**

**The build:** an **external tracer** for that harness (Sentry Agent Tracing spans, conversation ids, tokens/costs, "engine physics"), a 5-lane test matrix, two deep-dive runs, and a fixed fork of the harness born from what the traces found.

Rules I set myself: the harness is traced **unmodified** (the tracer observes from outside, the way Sentry's docs describe external tracing for custom harnesses); the tracer is not the subject (no self-instrumentation, no agent grading its own homework); and **a zero exit code is not evidence** — traces are verified when the Sentry CLI shows them.

## Demo

**▶ Watch the walkthrough (88 seconds, recorded from real runs):**
[**docs/demo-walkthrough.mp4**](https://github.com/McOmokaro/mini-swe-agent-traced/blob/main/docs/demo-walkthrough.mp4) — the crash on the pristine harness, the fixed fork completing *the same path*, live spans leaving for Sentry, and the evidence board. It shows the before/after crash scene, the `deep_v2` 13-step story, and the fork — everything below is reproducible from the linked repos.

*(Prefer to run it? The working link: clone the fixed harness and point it at any model — it will warn, not die. See **Code** below.)*

![the fixed harness completing the path that used to crash — both fix warnings visible on screen](https://raw.githubusercontent.com/McOmokaro/hackathon-submissions/main/gif-fix-run.gif)

![a live instrumented run — Tracer LIVE, spans sent to Sentry, run totals on screen](https://raw.githubusercontent.com/McOmokaro/hackathon-submissions/main/gif-live-traces.gif)

## Code

- **The fixes (try it):** [`github.com/McOmokaro/mini-swe-agent-traced`](https://github.com/McOmokaro/mini-swe-agent-traced) — MIT fork of the upstream (attribution kept, fork notice included), **5 files, +163/−21**, tests **10/10**, **CI green: pytest 674 passed / 0 failed** (the two inherited CI workflows were also repaired in the fork).
- **The tracing rig:** the external tracer + matrix runner + deep-dive lanes + every span-level audit file (`runs/*.jsonl`), so each number in this post can be checked against its raw record.

```bash
git clone https://github.com/McOmokaro/mini-swe-agent-traced
cd mini-swe-agent-fixed
PYTHONPATH=src python -m minisweagent.run.hello_world --task "Create hello.txt and verify it"
```

## How I Traced My Agent with Sentry

The tracer hooks the harness's documented subclassing points (`run` / `query` / `execute_actions`) and emits Sentry Agent Tracing spans — the harness itself is never edited:

```
invoke_agent mini-swe-agent          gen_ai.invoke_agent    (one per run)
 └── step N                          mini.step              (one per loop iteration)
      ├── chat <model>               gen_ai.chat            (one per model call)
      └── execute_tool bash          gen_ai.execute_tool    (one per command)
```

- **Conversations:** every span carries `gen_ai.conversation.id` — multi-turn runs stay grouped as one conversation.
- **Model calls:** OTEL-shaped transcripts (`gen_ai.input.messages` / `output.messages`) plus token usage per call.
- **Tool calls:** the exact command, return code, output size, and error state per execution — broken calls get error status.
- **Run totals on the root span:** tokens in/out, cost, broken tool calls, wasted tokens, exit status.
- **Engine physics** (what I hadn't seen measured anywhere): `mini.run.model_time_ms` vs `mini.run.tool_time_ms`, `mini.run.engine_share_pct`, `mini.run.output_tokens_per_s`, `mini.run.avg_model_call_ms`.

## What the Traces Showed

### 1. Performance (latency, tokens, cost)

Five lanes, real models, all Sentry-verified:

| # | Scenario | Model | Tokens | Cost | What it shows |
|---|---|---|---|---|---|
| H1 | full tools, long context | nemotron-3-ultra-550b | 12,495 | $0.004119 | a real agent loop, 6 tool calls |
| H2 | **zero tool calls** (control) | nemotron-3-ultra-550b | 563 | $0.000645 | chat-only conversations group cleanly |
| H3 | error injection + recovery | nemotron-3.5-lightning | 21,395 | — | 2 broken tool calls, agent recovers |
| H4 | broken tools / runaway | nemotron-3-nano-omni | **1,270,713** | — | 114 tool calls — a real runaway, quantified |
| H5 | **multi-turn × 3** | nemotron-3-ultra-550b | 42,308 | $0.013961 | 3 turns, **ONE** conversation |

The deep dive (`deep_v2`) is the centerpiece: a genuine obstacle course — a bash script with a real syntax error, a CSV with a corrupted value — no injections. The agent read, diagnosed, fixed, verified, reported. Sentry captured **40 spans in one tree**; the waterfall reads like a lab notebook:

| Step | Thought → action | Exit |
|---|---|---|
| 1 | survey the directory | 0 |
| 2 | read the script — spots the missing `;` | 0 |
| 3 | read the CSV — spots `two` where 2 belongs | 0 |
| 4–5 | patch, then re-read to confirm | 0 |
| 6 | **run it, asking for the exit code → 0** | 0 |
| 7–8 | patch the CSV, re-read | 0 |
| 9–10 | compute the sum → write it → read it back (**6**) | 0 |
| 11–12 | write the report → verify it | 0 |
| 13 | submit | — |

**13 steps · 31,907 tokens · $0.002138.** And underneath it, the number I would frame:

> **99.6% of this agent's life was spent thinking. 0.4% doing.**
> 35,088 ms of model time vs 148 ms of running commands (stored values 35,088.1 / 148.1, rounded). ~41 generated tokens/second. Average single thought: 2.7 seconds.

Everyone assumes agents are busy running tools. They aren't. They're *thinking* — and that's where the tokens, the latency, and the dollars go.

### 2. What went wrong

Two defects that kill real runs — with the symptom visible *in the traces*:

- **Every run crashed at step one** on any model outside LiteLLM's registry: the first `chat` span failed in **4–16 milliseconds** with `ValueError: Please set model.context_window`, and the root `invoke_agent` closed as `internal_error`. The model was fine; the harness died before making a single API call.
- **Finished runs died at the cost step**: a completed API call followed by `RuntimeError: Error calculating cost for model …`. Free-tier models crashed too — a computed cost of 0.0 was treated as an error.

![the crash, as captured in the film — the pristine harness dying at step one](https://raw.githubusercontent.com/McOmokaro/hackathon-submissions/main/frame-crash.png)

Plus two measured rather than experienced: the **1.27M-token runaway** (H4 — a loop, made visible step by step) and a **dead model string** (`glm-5.3`, end-of-lifed on its endpoint with HTTP 410 — caught by probing before the run).

### 3. How it was fixed

The right response to a defect is not a fresh agent. It's a fix, with tests, in the thing itself:

- **Fix 1 — context window:** resolution chain — explicit config → LiteLLM registry → `MSWEA_CONTEXT_WINDOW` → safe default **with a warning**. It cannot crash on an unknown model anymore.
- **Fix 2 — cost tracking:** default now **warns and continues**; `cost_tracking: 'error'` restores strict behavior; `'ignore_errors'` stays silent.

**Before → after, both in Sentry:** `real_h1_v1`'s first `chat` span dies at ~4–16 ms — while `fixed_v1` (same harness + fixes, same tracer, no workarounds) completes: 13 spans, 4 steps, `Submitted`:

```
WARNING litellm_model: Cost for 'nvidia_nim/...' is 0.0 (free or unregistered model); continuing.
conversation fixed_v1 → 13 spans {chat 4, execute_tool 4, step 4, invoke_agent 1}
5045/305 tokens · exit_status: Submitted
```

![the fixed fork completing the same unregistered-model path — live, in the film](https://raw.githubusercontent.com/McOmokaro/hackathon-submissions/main/frame-fixed-run.png)

## Traces and Screenshots

![the evidence board — every number in this post, read from the raw trace exports](https://raw.githubusercontent.com/McOmokaro/hackathon-submissions/main/frame-evidence.png)

![a live instrumented run — spans leaving for Sentry, run totals on screen](https://raw.githubusercontent.com/McOmokaro/hackathon-submissions/main/frame-traced-live.png)

All screenshots below are from the live Sentry project (Agent Tracing, conversation view):

**① Conversations list — all lanes visible** · **② deep_v2 waterfall — the 13-step tree (the money shot)** · **③ one step expanded — its chat + execute_tool children nested** · **④ span detail — `gen_ai.conversation.id` + engine-physics attributes** · **⑤ a broken tool call (H3/H4) with error status** · **⑥a H1 — the crash span / ⑥b fixed_v1 — the clean run** · **⑦ H5 — three turns in one conversation**

*(Image slots are filled at publish time from the project — the list above is exactly what to look for; each maps 1:1 to a claim in this post.)*

## Bonus

- **Conversations:** H5 groups **three complete turns into one conversation** (42,308 tokens, $0.013961) — the multi-turn story in one view.
- **Broken tool calls:** H3 and H4 each show **2 broken tool calls** (deterministic injections for reproducibility; the same span shape occurs naturally when a command times out or exits abnormally) — and the agent recovering.
- **Wasted tokens:** H4's runaway is arithmetic in Sentry — **114 tool calls, 1,270,713 tokens**, attributed step by step. That number is the cost of a bad strategy, and until you trace it, you can't see it.

## How this was verified (the receipts habit)

Because "trust me, I traced it" is worth as much as no trace at all:

- **CLI-verified, not screenshot-verified:** every conversation, span, token count and cost in this post was re-read back *from Sentry itself* with the Sentry CLI after the runs — the UI screenshot is the illustration, the CLI output is the proof.
- **The claims were audited by outside tooling, not by me:** the public fork was run through external preflight/audit tooling that checks a submission against the actual challenge rules — instrumentation, traces-and-screenshots and the debug narrative all passed *with quoted evidence pulled from the repo*; the remaining flags at audit time were "no demo video yet"—which is exactly what the video above resolves.
- **The fix ships under CI:** the fork runs the upstream project's own test suite on every push — **674 passed / 0 failed** — plus lint, docs build and link checks. Two inherited workflows were themselves broken in the fork (pylint checked a path that no longer exists post-`src/` migration; one stale test asserted the old crash as correct behavior) — both repaired, receipts in the Actions tab.
- **Fail closed:** anything I couldn't verify is labeled unverified in the honesty block below, not quietly rounded up.

## The honesty block

Because a trace you can't trust is worse than no trace:

- The **stub runs** (scripted responses, used to verify the code offline) are synthetic and labeled — one even reached Sentry during testing; it says so.
- H3's "streaming" dimension is **not claimed** — the harness's LiteLLM path doesn't stream. I'd rather say that than invent a metric.
- Models Sentry can't price show **$0.00** in its Cost column; tokens and latency are real regardless.
- Two lanes were re-mapped mid-build when a model reached end-of-life; the substitution is documented, not glossed.
- The crash spans (H1) are real failures of a real pristine harness — that's the point of the post, not an embarrassment.

## Reproduce it

The tracer, runner, and every audit file live in the `sentry-mini` repo (tracer `mini_tracer.py`, matrix runner `run_harness.py`, deep-dive `run_deep.py`, fixed-fork check `fork_check.py`). Verification transcripts with the raw Sentry CLI output back every number here.

```bash
# offline verification (no credentials, scripted responses, real code paths)
python3 run_harness.py --harness H4 --stub --conversation-id demo_h4

# verify arrival in Sentry — the only accepted proof
sentry agent-conversation list <org>/<project> --period 1h
```

**What's next:** move the two fixes **upstream** as a PR (both are backward-compatible — `context_window=` still wins; strict cost mode still available), add reasoning-token share per step, and point the fixed harness at a genuine GitHub issue.

**Links:** [Fork (try it)](https://github.com/McOmokaro/mini-swe-agent-traced) · [Upstream](https://github.com/SWE-agent/mini-swe-agent) · Screenshots live in this post; traces are in my Sentry project (Agent Tracing is on the free plan — worth enabling for any agent you run).

*If you take one thing: **trace the smallest version of the thing you're scared of.** The 100-line agent still crashed — and the trace is the only reason I know exactly why, where, and how long it took to fail.*
