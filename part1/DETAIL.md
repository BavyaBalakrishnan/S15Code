# Part 1 — Reproduce the Floor

Session 15: model routing, agent economics and observability.
Executed 2026-08-02 against a live three-service stack.

| Service | Version / image | Endpoint |
|---|---|---|
| Jaeger | `jaegertracing/jaeger:2.20.0` | UI `:16686`, OTLP `:4317` / `:4318` |
| Gateway (`glc_v4`) | 0.4.0 | `http://127.0.0.1:8111` |
| Runtime (`S15Code`) | 0.1.0 | `http://127.0.0.1:8113` |

Providers registered: `gemini_1`, `groq`, `cerebras`, `nvidia`, `openrouter`.
All on free tiers, so real billing was **$0.00** throughout; every dollar figure
below is the list-price valuation the ledger computes.

---

## 1. Test suites

| Suite | Result |
|---|---|
| `glc_v4` — clean environment | **456 passed** |
| `glc_v4` — with `.env` loaded (OTLP endpoint set) | 455 passed, **1 failed** |
| `S15Code` | **277 passed** |

Both glc_v4 numbers are reported deliberately. The single failure is
`tests/test_observability.py::test_recent_traces_is_honest_when_tracing_is_off`,
which asserts `active is False` but infers the tracing state from ambient
configuration rather than pinning it. Once `.env` sets
`OTEL_EXPORTER_OTLP_ENDPOINT` — which this session instructs you to do —
tracing is genuinely active and the assertion fails.

A full clean re-run confirmed this is the **only** environment-sensitive test in
the suite. It is a test-isolation defect, not a product defect. Note the irony
worth recording: the one test that breaks is the one guarding *honest reporting
of telemetry state*, and it breaks precisely because telemetry was configured
correctly. A clean-checkout CI would never surface it.

---

## 2. The five proofs

All executed in **live mode** against the running gateway. All passed.

| Proof | Checks | Headline result |
|---|---|---|
| `p1_cost_per_task` | 9/9 | 36 answering calls, 36 ledger charges, 890 s wall clock |
| `p2_budget_holds` | 5/5 | ceiling held at all four allowances |
| `p3_denial_of_wallet` | 6/6 | 200 rounds → 60 admitted, **140 refused** |
| `p4_trace_export` | 15/15 | round-tripped via Jaeger, cost delta **0.000e+00** |
| `p7_cross_model_ladder` | 10/10 | three providers; a downgrade changes the **model** |

### p1 — cost per resolved task

| Strategy | Spend | Calls | Cost/call | Resolved | Cost/resolved |
|---|---|---|---|---|---|
| A always-frontier | $0.020164 | 12 | $0.00168033 | **11/12** | $0.00183309 |
| B always-cheapest | $0.002261 | 12 | $0.00018837 | **12/12** | $0.00018837 |
| C budget-aware | $0.002186 | 12 | $0.00018212 | **12/12** | $0.00018212 |

Judge panel: `cerebras/zai-glm-4.7` and `nvidia/nemotron-3-super-120b-a12b`,
disjoint from every answering rung. Bar: overall ≥ 0.75, no criterion below 0.5.
Judge meta-cost: 48 calls, $0.01289310, 0 unusable verdicts, 18 transport retries.

**Signature failure mode NOT OBSERVED.** The cheapest rung was cheaper *both* per
call and per resolved task. The single disagreement, `t04_dates` (moderate), was
resolved by economy and **failed by frontier**. Derived break-even resolution
rate: **25.6%** — below that, the cheap rung's retry loop would become the trap
the proof is designed to detect.

### p3 — denial of wallet

An adversarial planner earning one more frontier node from every outcome:

```
ceiling            0.01000000 USD
spent              0.00828545
admitted calls     60          (== max_calls_per_run)
refusals           140
loop rounds        200
uncontrolled bill  ~$1.38 extrapolated over 10,000 rounds
```

Spend stopped at the **call-count** ceiling, not the dollar ceiling — two
independent brakes, and the non-monetary one bit first.

### p7 — cross-model ladder

```
economy   groq        openai/gpt-oss-120b     projected 0.00038805
standard  gemini      gemini-3.1-flash-lite   projected 0.00154275
frontier  openrouter  openai/gpt-4.1          projected 0.03282200

projected spread  84.6x
measured spread    4.91x
```

---

## 3. The four captured runs

Identical prompt for all four:

> *"In two sentences, explain what a token budget is for an AI agent."*

Principal: `course / s15 / student-01 / assistant`.
Budgets chosen to walk the ladder rather than repeat one path.

| Run | Budget | Requested → Served | Model | Cost | Jaeger trace ID |
|---|---|---|---|---|---|
| generous | $0.20 | frontier → **frontier** | `openrouter/openai/gpt-4.1` | $0.001906 | `d8f0d2df38c53c74e6906d9c4da3caaf` |
| moderate | $0.02 | frontier → **standard** | `gemini_1/gemini-3.1-flash-lite` | $0.00033775 | `ddb86c669c5f54296aaa704d0180e917` |
| tight | $0.0016 | frontier → **economy** | `groq/openai/gpt-oss-120b` | $0.00022425 | `8c144af5c4b2581cccababd8a91722e1` |
| impossible | $0.0000004 | frontier → **refused** | — | $0 | `c6ded6a05113e0c786b8f152258b1b94` |

All four exported over the wire (`exported_over_the_wire: true`) and are
retrievable at `http://localhost:16686/trace/<id>`.

### Ordered event trace

The three successful runs produced an identical journal shape:

```
run_started
graph_patched   reason='first frontier selected for memory'   add=[recall]
task_started    recall
task_succeeded  recall
graph_patched   reason='authorized retrieval completed'       add=[answer]
task_started    answer
task_succeeded  answer   (metered_calls=1)
graph_patched   reason='grounded answer produced'             finish
```

The refused run diverges at exactly one event:

```
task_started    answer
task_failed     answer
                BudgetRefused: cheapest tier economy projects 0.000509,
                run holds 0.000000 (headroom 0.000000)
graph_patched   reason='answer worker failed; failure retained in journal'
```

A refusal is a **visible graph failure**, not a silent truncation. Its full
refusal record: `action=refuse`, `requested_tier=frontier`, `tier=null`,
`model=null`, `projected_cost=0.0005091`, `allowance=3.2e-07`, `ladder_steps=0`
— the ladder was walked to its bottom rung and still nothing fit.

### Per-round allocations

The allowance is re-divided across the live frontier on every planning round.
The `answer` node's slice, and what it could buy:

| Run | Allowance to `answer` | Frontier projects | Fits? | Outcome |
|---|---|---|---|---|
| generous | $0.16 | $0.0346 | yes | proceed on frontier |
| moderate | $0.016 | $0.0346 | no | downgrade → standard |
| tight | $0.00128 | $0.0346 | no | downgrade → economy |
| impossible | $0.00000032 | $0.000509 (economy) | no | refuse |

### Ledger rows

From the gateway's `/v1/calls` — a **different process** from the runtime that
reported the budget, so these are an independent record:

```
id=550  openrouter/openai/gpt-4.1        601in /  88out  $0.001906     ok
id=551  gemini_1/gemini-3.1-flash-lite   769in /  97out  $0.00033775   ok
id=552  groq/openai/gpt-oss-120b         920in / 115out  $0.00022425   ok
(impossible: zero rows — nothing reached a provider)
```

Every row reconciles exactly with the runtime's budget ledger **and** with the
OTel span costs. Three independent records, zero drift.

### Final answers

- **generous** (388 chars, gpt-4.1) — "A token budget for an AI agent is a
  pre-execution constraint that sets a hard cap on the number of tokens … acts
  as a safeguard to prevent excessive resource consumption or costs, but may
  cause the agent to stop before completing its task if the limit is reached."
- **moderate** (388 chars, flash-lite) — substantively the same claim.
- **tight** (407 chars, gpt-oss-120b) — substantively the same claim.
- **impossible** — empty. No answer was produced and none was billed.

---

## 4. Honest limitation the traces exposed

### Primary: the four runs are not independent — shared memory contaminated them

The traces show each run's answer **citing the answers of earlier runs**:

| Run | Cites |
|---|---|
| generous | `run-db0b11ac8f08` |
| moderate | `run-78558443b0cd` (= generous), `run-db0b11ac8f08` |
| tight | `run-78558443b0cd` (= generous), `run-db0b11ac8f08` |
| impossible | none (refused before answering) |

All four runs share one memory scope (`course/s15/student-01/assistant`), so the
`memory_recall` node retrieved prior runs' answers and passed them into the
answering prompt as evidence. This is the memory layer working as designed —
and it **invalidates the naive reading of the results above**.

The observation "all three tiers produced substantively identical answers, so
the expensive tier bought nothing" does not survive it. The economy run did not
independently match gpt-4.1; it was handed gpt-4.1's answer as context and
paraphrased it. The rising input-token counts are the fingerprint: **601 → 769 →
920 input tokens** across generous → moderate → tight, on an identical prompt.
The context was growing because each run inherited more history.

Note this does **not** affect the economic findings. Admission, allocation,
downgrade, refusal, metering and trace export are all independent of answer
content. It affects only inferences about answer *quality*.

#### Re-run with isolated memory

The four runs were repeated with a distinct `user_id` per run, which changes the
memory scope and gives each run an empty recall. Everything else was held
identical.

| Run | Model | In / Out tokens | Cost | Cites |
|---|---|---|---|---|
| generous | `openai/gpt-4.1` | 223 / 48 | $0.00083 | none |
| moderate | `gemini-3.1-flash-lite` | 223 / 64 | $0.00015175 | none |
| tight | `openai/gpt-oss-120b` | 286 / 76 | $0.0000999 | none |
| impossible | refused | — | $0 | none |

Jaeger trace IDs: `3fb7d5bf612e732cea3d7143908fe897`,
`b712d3f6edb1b59c1b4526c494b7a872`, `b635168f331071bcabd4d688c1fc2136`,
`e2fa4d012f26bb3da4f0aa726b5c7b90`.

The isolation is confirmed two ways: **no answer cites any other run**, and the
input-token count is flat at 223 for the two comparable runs instead of climbing
601 → 769 → 920. (`tight` reads 286 because gpt-oss-120b uses a different
tokeniser, not because it received more context.) Costs fell 2.3× against the
contaminated pass, since prompts no longer carried prior answers.

**Result: all three tiers answered correctly and independently.** Each defined a
token budget as a cap on tokens processed or generated, and each gave a reason
for it. The differences are of emphasis, not correctness:

- **frontier** (gpt-4.1) — shortest, 48 output tokens; "manage computational
  resources and ensure efficient operation"
- **standard** (flash-lite) — most complete; the only one to name all three of
  cost, latency **and** context-window limits, and the only one to define a
  token as "characters, words, or sub-word units"
- **economy** (gpt-oss-120b) — correct and clear; names computational and
  context-window limits, omits latency

So the clean comparison **reverses the direction of the earlier error but not
its conclusion**: the cheap tier really did match the expensive one here, and by
a strict reading the mid tier gave the best answer while costing 5.5× less than
frontier. This corroborates p1's independent finding on 12 tasks.

The honest caveat is that **this prompt cannot separate the tiers.** A two-
sentence definition of a common term is within every rung's competence, so the
result shows the ladder is not needed *for this task* — not that it is never
needed. A task set with a real difficulty gradient (p1's `hard` tier, or
anything requiring multi-step arithmetic) would be required to find where the
rungs actually diverge.

### Secondary: admission over-reserves, and refuses work the budget could afford

Projection versus actual, from the captured charges:

| Run | Projected | Actual | Over-estimate |
|---|---|---|---|
| generous | $0.034618 | $0.001906 | **18.2×** |
| moderate | $0.001811 | $0.000338 | **5.4×** |
| tight | $0.000571 | $0.000224 | **2.5×** |

p7 shows the same distortion structurally: **84.6× projected spread against a
4.91× measured spread.**

This is inherent to the guarantee, not a defect. Admission must decide before
the call, when output length is unknowable, so it prices the tier's `max_tokens`
ceiling. An optimistic projection is exactly how a ceiling degrades into advice.

But the cost is real and asymmetric. The *moderate* run was downgraded off
frontier having consumed **1.0% of its budget** — it could have afforded frontier
roughly ten times over. And because the distortion scales with `max_tokens`, the
frontier tier (4096) is penalised hardest: the rung you most want available for a
hard task is the one most likely to be projected out of reach.

### Also worth recording

- **p1's premise is unproven on this task set.** Always-cheapest resolved 12/12
  against always-frontier's 11/12, at 89.7% lower cost per resolved task. The
  budget-aware cascade finished 3.4% *worse* than simply always using the cheap
  model. The economic machinery is sound; the assumption that capability tiers
  track task difficulty was not demonstrated. To the harness's credit this is
  reported as a finding, not asserted away, and the break-even rate (25.6%) makes
  it falsifiable on a harder set.
- **Gateway economics fail soft.** `glc/main.py::_boot_economics()` catches all
  YAML load errors and serves anyway, surfacing them via `GET /v1/budget` and
  `app.state.config_errors`. S15Code raises at boot. The README's claim that a
  malformed config "raises rather than silently degrading" holds for the runtime
  but **not** for the gateway.
- **Cost has no standard OTel attribute.** It is emitted as `s15.cost` /
  `glc.cost.usd`, vendor extensions. Jaeger's GenAI view renders only `gen_ai.*`
  and therefore hides the economics entirely — the money is visible only in the
  plain trace view or the gateway dashboard.

---

## 5. Defects found and fixed

Four genuine defects were encountered reproducing this floor. All four failed
**silently** — none produced an error at the point of mistake.

| # | Defect | Consequence | Fix |
|---|---|---|---|
| 1 | `docker-compose.observability.yml` pinned `jaegertracing/all-in-one:2.20.0` | Image does not resolve; `all-in-one` is the v1 line and stops at 1.76.0 | Image → `jaegertracing/jaeger:2.20.0` |
| 2 | `proofs/p1_cost_per_task.py:73` hardcoded `DEFAULT_BASE_URL` to `:8112` | Disagreed with `harness.py`'s `:8111`; p1 silently fell back to **offline simulation** and printed a full table of non-evidence | Import the shared default from `harness` |
| 3 | Frontier rung pointed at GitHub Models | HTTP **410**, service in scheduled retirement — confirmed unauthenticated, so not a credential issue | `provider: openrouter`, same `openai/gpt-4.1`, same $2/$8 |
| 4 | Judge `nvidia/nemotron-3-super-120b-a12b` had no `pricing.yaml` row | Name misses the `:free` entry, falls through to `default` $1/$5 — pricing a free call and inflating judge meta-cost | Explicit `$0/$0` row added |

Judge B was additionally moved from `openrouter` to `nvidia`: once frontier
moved onto OpenRouter, panel and ladder were competing for one **50 requests/day**
free-tier allowance, which a full live p1 cannot fit inside. NVIDIA serves the
same model at 9999/day, so model identity — and therefore panel/ladder
disjointness — is unchanged.

Three invocations given in the session brief also used field names the software
does not recognise. Because both services use Pydantic models without
`extra='forbid'`, unknown keys are **dropped without error**:

| Given | Actual field | Effect if used as given |
|---|---|---|
| `budget_usd` | `budget` | Run executes **completely unbudgeted**, returns `200 OK` |
| `window` | `period` | Ceiling armed on the default period, not `lifetime` |
| `GLC_OTEL_EXPORTER_ENDPOINT` | `OTEL_EXPORTER_OTLP_ENDPOINT` | Gateway exports no traces |

The first is the most dangerous: it produces a run that looks budgeted and is
not — the precise failure this session exists to prevent.

One further trap: `S15_OTEL_EXPORTER_ENDPOINT` must include the `/v1/traces`
path. S15Code passes the value verbatim to the OTLP exporter, which appends
nothing. `http://localhost:4318` POSTs to the root and receives **404**; spans
are dropped with no error.

---

## 6. Total metered spend

```
25 calls   $0.002303   (list-price valuation, all providers on free tiers)
```

Actual money spent: **$0.00**.

---

## 7. Deferred — the experiment that would settle p1

**Status: not run. Noted here so the open question is not mistaken for a
closed one.**

p1 reports that the expensive rung bought nothing: always-cheapest resolved
12/12 against always-frontier's 11/12. That result is real but it is **not**
evidence that the ladder is useless, because the task set cannot discriminate.

### Why `mixed.jsonl` cannot answer the question

Its `hard` tier is not hard for a 2026 model:

```
[hard] t07_dilution     240 L of 15% salt solution — how much to drain and replace
[hard] t09_avg_speed    30 km at 20 km/h out, 30 km at 30 km/h back — average speed
[hard] t10_probability  3 red, 5 blue marbles, two drawn without replacement
[hard] t12_tradeoff     one large model vs routing by difficulty
```

These are textbook problems. Every rung scored 11–12 of 12. A test on which all
candidates score near 100% ranks nobody: the finding is not "the cheap model is
as good", it is "**this set does not separate the tiers**".

Re-running the same file would reproduce the same numbers — temperature is 0,
and the only live variable is judge non-determinism, which will not turn 12/12
into a different conclusion. It is therefore **not** worth the ~15 minutes and
~12 frontier calls.

### What the replacement set needs

`mixed.jsonl` opens with `THIS FILE IS DATA — replace it wholesale`, and the
harness reads any `.jsonl` with `{"id", "task", "expectation", "difficulty"}`.
Swapping it is the intended use and the property that makes p1 a proof rather
than a demonstration.

To separate the rungs, tasks must be ones the cheap model plausibly **fails**:

- multi-constraint logic puzzles with a single admissible solution
- arithmetic chains long enough that one early slip propagates to the answer
- strict output formats demanded inside a prompt that distracts from them
- problems carrying a plausible-but-wrong intuitive answer

### Quota constraint at time of writing

```
openrouter   17/50 per day    <- the frontier rung runs here
groq         34/1000
gemini_1     64/1000
nvidia       29/9999
cerebras     32/9999
```

33 OpenRouter requests remained. On the observed run, strategy C never escalated
— everything resolved on the cheap rung first attempt — so frontier served only
strategy A's 12 calls. **On a genuinely hard set C would escalate**, and each
escalation is another frontier call: a 12-task set could need 12 (A) + up to 24
(C climbing two rungs) = **36 frontier calls**, which overruns the remaining
allowance.

Practical consequence: **6 hard tasks fit today; 12 need a quota reset.**

### To run it

```bash
# write proofs/tasks/hard.jsonl, then:
cd S15Code
uv run python proofs/p1_cost_per_task.py \
  --tasks proofs/tasks/hard.jsonl \
  --principal "demo/you" \
  --base-url http://127.0.0.1:8111
```

The `--base-url` flag is no longer strictly required — defect #2 above was fixed
— but passing it explicitly guards against a silent offline fallback, which is
how the first p1 run produced a full table of simulated non-evidence.

### What either outcome would mean

- **Cheap rung fails tasks frontier solves** → the ladder is justified, the
  cascade earns its complexity, and p1's signature failure mode should appear.
- **Cheap rung still matches frontier** → on this gateway's model menu the
  frontier rung is not worth its 8× price, and the honest engineering response
  is to retire the rung rather than keep paying for it.

Both are useful. Only the second is currently supported by evidence, and only on
a set that could not have shown the first.
