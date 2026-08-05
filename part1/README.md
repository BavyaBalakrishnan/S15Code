# Session 15, Part 1 — Reproduce the Floor

Both test suites, the five proofs, and four captured runs with the six required
artefacts each. Executed live against `glc_v4` on 2026-08-02/03 with Jaeger
receiving OTLP on `:4318`.

Full working detail, including defects found and a deferred follow-up experiment,
is in [`DETAIL.md`](DETAIL.md).

---

## 1. Both suites

| Suite | Result |
|---|---|
| `glc_v4` — clean environment | **456 passed** |
| `glc_v4` — with `.env` loaded (OTLP endpoint set) | 455 passed, **1 failed** |
| `S15Code` | **277 passed** |

Both `glc_v4` numbers are reported deliberately. The single failure is
`tests/test_observability.py::test_recent_traces_is_honest_when_tracing_is_off`,
which asserts `active is False` but infers the tracing state from ambient
configuration instead of pinning it. Once `.env` sets
`OTEL_EXPORTER_OTLP_ENDPOINT` — which this session instructs you to do — tracing
is genuinely active and the assertion fails.

A full clean re-run confirmed this is the **only** environment-sensitive test in
the suite. It is a test-isolation defect, not a product defect. Worth recording:
the one test that breaks is the one guarding *honest reporting of telemetry
state*, and it breaks precisely because telemetry was configured correctly. A
clean-checkout CI would never surface it.

## 2. The five proofs

All executed in **live mode** against the running gateway. All passed. Each row
links to the proof's own machine-readable output, exactly as written to
`proofs/out/` — every check, every fact, every number behind the summaries below.

| Proof | Checks | Headline | Log |
|---|---|---|---|
| `p1_cost_per_task` | 9/9 | 36 answering calls, 36 ledger charges, 890 s | [json](logs/p1_cost_per_task.json) |
| `p2_budget_holds` | 5/5 | ceiling held at all four allowances | [json](logs/p2_budget_holds.json) |
| `p3_denial_of_wallet` | 6/6 | 200 rounds → 60 admitted, **140 refused** | [json](logs/p3_denial_of_wallet.json) |
| `p4_trace_export` | 15/15 | round-tripped via Jaeger, cost delta **0.000e+00** | [json](logs/p4_trace_export.json) |
| `p7_cross_model_ladder` | 10/10 | three providers; a downgrade changes the **model** | [json](logs/p7_cross_model_ladder.json) |

Absolute home paths in these files are replaced with `<repo>` / `<path>` / `<tmp>`;
nothing else is altered, and each remains valid JSON with its `ok` flag and check
list intact.

Two results worth pulling out.

**`p3` — an adversarial planner that earns one more node from every outcome,
forever:**

```
ceiling            0.01000000 USD
spent              0.00828545
admitted calls     60          == max_calls_per_run
refusals           140
loop rounds        200
uncontrolled bill  ~$1.38 extrapolated over 10,000 rounds
```

Spend stopped at the **call-count** ceiling, not the dollar ceiling — two
independent brakes, and the non-monetary one bit first, which is the correct
ordering because a call ceiling holds even when every price estimate is wrong.

**`p7` — the ladder is genuinely cross-model:**

```
economy   groq        openai/gpt-oss-120b     projected 0.00038805
standard  gemini      gemini-3.1-flash-lite   projected 0.00154275
frontier  openrouter  openai/gpt-4.1          projected 0.03282200

projected spread  84.6x        measured spread  4.91x
```

## 3. The four captured runs

Identical prompt for all four:

> *"In two sentences, explain what a token budget is for an AI agent."*

Principal `course / s15 / <per-run user> / assistant`. Budgets chosen to walk the
whole ladder rather than repeat one path. **Each run uses a distinct `user_id`, so
each has its own memory scope** — see §4 for why that matters.

| | Budget | Requested → Served | Model | Cost | Jaeger trace ID |
|---|---|---|---|---|---|
| **A** generous | $0.20 | frontier → **frontier** | `openrouter/openai/gpt-4.1` | $0.00083 | `3fb7d5bf612e732cea3d7143908fe897` |
| **B** moderate | $0.02 | frontier → **standard** | `gemini_1/gemini-3.1-flash-lite` | $0.00015175 | `b712d3f6edb1b59c1b4526c494b7a872` |
| **C** tight | $0.0016 | frontier → **economy** | `groq/openai/gpt-oss-120b` | $0.0000999 | `b635168f331071bcabd4d688c1fc2136` |
| **D** impossible | $0.0000004 | frontier → **refused** | — | $0 | `e2fa4d012f26bb3da4f0aa726b5c7b90` |

Same question, four behaviours, driven only by the ceiling.

### Run A — generous, $0.20 · `run-bd2da107fb27`

**Prompt** — as above.
**Tier and model** — requested `frontier`, served `frontier`, decision `proceed`.
`openrouter / openai/gpt-4.1`.
**Ordered event trace**

```
1 run_started
2 graph_patched    reason='first frontier selected for memory'   add=[recall]
3 task_started     recall
4 task_succeeded   recall
5 graph_patched    reason='authorized retrieval completed'       add=[answer]
6 task_started     answer
7 task_succeeded   answer   (metered_calls=1)
8 graph_patched    reason='grounded answer produced'             finish
```

**Jaeger trace ID** — `3fb7d5bf612e732cea3d7143908fe897`, 10 spans
(`run 1 · agent_loop 3 · plan 3 · node 2 · provider_call 1`).
**Ledger row** — from the gateway's `/v1/calls`, a *different process* from the
one reporting the budget:

```
id=553  openrouter/openai/gpt-4.1  223in / 48out  $0.00083  status=ok
```

**Final answer** (223→48 tokens)

> A token budget for an AI agent refers to the maximum number of tokens (words or
> characters) that the agent can process or generate in a given interaction or
> task. This limit helps manage computational resources and ensures efficient
> operation within technical constraints.

### Run B — moderate, $0.02 · `run-d0d3d660fd07`

**Prompt** — *"In two sentences, explain what a token budget is for an AI agent."*
(identical to every run; principal `course / s15 / iso-moderate / assistant`)

**Tier and model** — requested `frontier`, served **`standard`**, decision
**`downgrade`**. `gemini_1 / gemini-3.1-flash-lite`.

Why it downgraded, with the numbers from these runs:

```
budget                        $0.020000
minus 20% reserve             $0.016000   <- allowance allocated to `answer`
frontier worst-case projection $0.033480   <- Run A's recorded projection
                                            (max_tokens 4096 x $8/Mtok output)
0.033480 > 0.016000  ->  does not fit  ->  downgrade one rung
standard projection            $0.001625   ->  fits comfortably
```

**Downgraded having spent $0.00** — the decision is driven by the per-node
allowance against a worst-case projection, not by money already consumed. Actual
cost came to $0.00015, so this run used **0.76%** of its ceiling while being
refused the tier it asked for.

**Ordered event trace**

```
1 run_started
2 graph_patched    reason='first frontier selected for memory'   add=[recall]
3 task_started     recall
4 task_succeeded   recall
5 graph_patched    reason='authorized retrieval completed'       add=[answer]
6 task_started     answer
7 task_succeeded   answer   (metered_calls=1)
8 graph_patched    reason='grounded answer produced'             finish
```

**Jaeger trace ID** — `b712d3f6edb1b59c1b4526c494b7a872`, 10 spans
(`run 1 · agent_loop 3 · plan 3 · node 2 · provider_call 1`).

**Ledger row**

```
id=554  gemini_1/gemini-3.1-flash-lite  223in / 64out  $0.00015175  status=ok
```

**Final answer**

> A token budget refers to the maximum number of tokens—representing characters,
> words, or sub-word units—that an AI model is permitted to process or generate
> within a single interaction. This constraint is typically enforced to manage
> computational costs, ensure response latency, and adhere to the technical
> context window limits of the underlying architecture.

### Run C — tight, $0.0016 · `run-894e61e549d0`

**Prompt** — *"In two sentences, explain what a token budget is for an AI agent."*
(identical to every run; principal `course / s15 / iso-tight / assistant`)

**Tier and model** — requested `frontier`, served **`economy`**, decision
**`downgrade`** — **two rungs down**. `groq / openai/gpt-oss-120b`.

```
budget                         $0.0016000
minus 20% reserve              $0.0012800   <- allowance allocated to `answer`
frontier worst-case projection $0.0334800   -> does not fit
standard worst-case projection $0.0016250   -> still does not fit
economy  worst-case projection $0.0004374   -> fits
```

**Ordered event trace**

```
1 run_started
2 graph_patched    reason='first frontier selected for memory'   add=[recall]
3 task_started     recall
4 task_succeeded   recall
5 graph_patched    reason='authorized retrieval completed'       add=[answer]
6 task_started     answer
7 task_succeeded   answer   (metered_calls=1)
8 graph_patched    reason='grounded answer produced'             finish
```

**Jaeger trace ID** — `b635168f331071bcabd4d688c1fc2136`, 10 spans
(`run 1 · agent_loop 3 · plan 3 · node 2 · provider_call 1`).

**Ledger row**

```
id=555  groq/openai/gpt-oss-120b  286in / 76out  $0.0000999  status=ok
```

**Final answer**

> A token budget is the maximum number of text tokens (words, sub-words, or
> characters) that an AI model is allowed to process or generate in a single
> interaction. It limits the length of prompts and responses so the model stays
> within computational and context-window constraints.

### Run D — impossible, $0.0000004 · `run-68656ae2d7c5`

**Prompt** — *"In two sentences, explain what a token budget is for an AI agent."*
(identical to every run; principal `course / s15 / iso-impossible / assistant`)

**Tier and model** — **none served.** Requested `frontier`; the controller walked
the ladder to its cheapest rung, found even that unaffordable, and **refused**
before contacting any provider.

**Ordered event trace** — diverges at exactly one event:

```
1 run_started
2 graph_patched    add=[recall]
3 task_started     recall
4 task_succeeded   recall
5 graph_patched    add=[answer]
6 task_started     answer
7 task_failed      answer      <-- BudgetRefused
8 graph_patched    reason='answer worker failed; failure retained in journal'
```

Full refusal record:

```json
{"node_id": "answer", "action": "refuse", "requested_tier": "frontier",
 "tier": null, "model": null, "projected_cost": 0.0004374,
 "allowance": 3.2e-07, "ladder_steps": 0,
 "reason": "cheapest tier economy projects 0.000437, run holds 0.000000 (headroom 0.000000)"}
```

A refusal is a **visible graph failure**, not a silent truncation.

**Jaeger trace ID** — `e2fa4d012f26bb3da4f0aa726b5c7b90`, **9 spans** — one fewer
than the others, because a refused call never becomes a provider-call span. The
refusal is carried instead as a `budget.refused` event on the run span, with the
reason, spend and remaining allowance.

**Ledger rows** — **zero.** Nothing reached a provider.
**Final answer** — none.

### Reconciliation

For all three successful runs, three independent records agree exactly: the
runtime's budget ledger, the gateway's `/v1/calls` rows (written by a separate
process), and the OTel span costs. `p4` asserts the third against the first with a
delta of **0.000e+00**.

---

## 4. The honest limitation the traces exposed

**A first pass at these four runs was invalid, and the traces are what showed it:
the runs contaminated each other through shared memory.**

All four originally used one memory scope (`course/s15/student-01/assistant`), so
the `memory_recall` node retrieved *previous runs' answers* and passed them into
the answering prompt as evidence. Each answer cited its predecessors by run ID:

| Run | Cited |
|---|---|
| generous | `run-db0b11ac8f08` |
| moderate | `run-78558443b0cd` (= generous), `run-db0b11ac8f08` |
| tight | `run-78558443b0cd`, `run-db0b11ac8f08` |
| impossible | none — refused before answering |

The fingerprint is in the token counts. On an **identical** prompt, input grew:

```
contaminated:   601  ->  769  ->  920 input tokens
isolated:       223  ->  223  ->  286 input tokens
```

That climb was the context filling up with earlier answers. (286 in the isolated
run is `gpt-oss-120b`'s different tokeniser counting the same prompt, not extra
context.) Costs also fell 2.3x once prompts stopped carrying prior answers.

**What this invalidated.** The obvious reading of the first pass — *"all three
tiers produced near-identical answers, so the expensive tier bought nothing"* — does
not survive. The economy run did not independently match `gpt-4.1`; it was handed
`gpt-4.1`'s answer as context and paraphrased it.

**The fix and the re-run.** Giving each run a distinct `user_id` isolates the
memory scope. §3 reports the isolated runs, confirmed clean two ways: **no answer
cites any other run**, and input tokens are flat rather than climbing.

**What it did not affect.** Admission, allocation, downgrade, refusal, metering
and trace export are all independent of answer *content*, so every economic result
above stands. Only inferences about answer *quality* were compromised.

### A second limitation, structural rather than a mistake

**Admission over-reserves, and can refuse work the budget could afford.**

| Run | Projected | Actual | Over-estimate |
|---|---|---|---|
| generous | $0.033480 | $0.00083 | **40.3x** |
| moderate | $0.001625 | $0.00015175 | **10.7x** |
| tight | $0.000437 | $0.0000999 | **4.4x** |

These are the **isolated** runs. `DETAIL.md` reports the same ratios for the
contaminated pass (18x / 5.4x / 2.5x) — smaller because those prompts carried
prior answers, so actual input cost was higher against the same ceiling-driven
projection. Both are correct for their respective runs; the isolated figures are
the valid ones.

`p7` shows the same distortion structurally: an **84.6x projected spread against a
4.91x measured spread**.

This is inherent to the guarantee rather than a defect. Admission must decide
*before* the call, when output length is unknowable, so it prices the tier's
`max_tokens` ceiling. An optimistic projection is precisely how a ceiling degrades
into advice.

But the cost is real and asymmetric. Run B was downgraded off frontier having
consumed **1% of its budget** — it could have afforded frontier several times
over. And because the distortion scales with `max_tokens`, the frontier tier
(4096) is penalised hardest: the rung you most want available for a hard task is
the one most likely to be projected out of reach.

---

## 5. Reproducing this

```bash
# Jaeger
docker compose -f glc_v4/docker-compose.observability.yml up -d

# gateway, own terminal
cd glc_v4 && uv sync
cp .env.example .env                     # add GEMINI_API_KEY_1; never commit
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
uv run glc serve                         # :8111

# runtime, own terminal
cd S15Code && uv sync
export GLC_BASE_URL=http://127.0.0.1:8111
export S15_OTEL_EXPORTER_ENDPOINT=http://localhost:4318/v1/traces
uv run s15code serve                     # :8113

# suites
cd glc_v4   && uv run pytest -q
cd S15Code  && uv run pytest -q

# the five proofs — pass --base-url explicitly; an unreachable gateway
# silently falls back to offline simulation and prints it as a full table
uv run python proofs/p1_cost_per_task.py    --tasks proofs/tasks/mixed.jsonl --base-url http://127.0.0.1:8111
uv run python proofs/p2_budget_holds.py     --task "<any task>" --budget 0.02
uv run python proofs/p3_denial_of_wallet.py --task "<any task>" --budget 0.01
uv run python proofs/p4_trace_export.py     --task "<any task>" --budget 0.02 --otel-endpoint http://127.0.0.1:4318/v1/traces
uv run python proofs/p7_cross_model_ladder.py --task "<any task>"

# one budgeted run, then its span tree
curl -s localhost:8113/v1/agent/runs -H 'content-type: application/json' -d '{
  "prompt": "In two sentences, explain what a token budget is for an AI agent.",
  "budget": 0.02, "tenant_id": "course", "project_id": "s15",
  "user_id": "run-specific-id", "agent_id": "assistant" }' | jq '{run_id,status,budget}'

curl -s "localhost:8113/v1/agent/runs/<RUN_ID>/trace?endpoint=http://127.0.0.1:4318/v1/traces" | jq '.totals'
curl -s "http://localhost:16686/api/traces/<TRACE_ID>" | jq '.data[0].spans | length'
```

**Use a distinct `user_id` per run**, or the runs will contaminate each other as
described in §4.

Jaeger stores traces in memory, so the IDs above will not resolve on a fresh
collector. Span trees and refusal reasons are inlined here for that reason.

---

## Notes

Four defects were encountered reproducing this floor, all of which failed
**silently**: a Docker image tag that does not resolve, a proof pointing at the
wrong port (so it ran a simulation and printed it as data), a retired model
provider returning HTTP 410, and a missing price row that valued a free call at
$1/$5. Details in [`DETAIL.md`](DETAIL.md) §5.

Total metered spend for Part 1: **$0.002303** at list price across 25 calls; **$0
actual**, as every provider used here was on a free tier.
