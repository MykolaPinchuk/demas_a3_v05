Implementation Plan — Greenfield SWE-Bench Evaluation with SWE-agent (i0→i4)

Audience: the coding agent who will build and operate this project.
Scope: end-to-end plan from zero to a validated leaderboard using SWE-agent for execution and the official SWE-bench evaluator for scoring.
Principle: rapid iteration — start tiny, raise budgets only with evidence.

0) Objectives & guardrails

Primary goal: produce a trustworthy leaderboard of coding models on a curated subset of SWE-bench using SWE-agent for repo-aware edits and the official SWE-bench evaluator for scoring.

Keep it fast: tiny task slices, short timeouts, conservative concurrency; scale only after green gates.

Compute budget: use ≤ 80% of local CPU (16 threads → plan around 12 workers max).

Secrets: simple credentials.txt (gitignored) with API keys.

Model catalog: exactly the lists provided by the user (see PRD §5).

1) Iterations
i0 — Bootstrap (same day)

Outcome: a fresh repo that can run a single SWE-agent batch on 2–3 Lite/dev instances with one model and produce artifacts.

Create new repo + clean Python env.

Install SWE-agent and its minimal dependencies.

Confirm you can run sweagent CLI and produce outputs locally.

Prepare credentials.txt (gitignored). Load keys into env at runtime.

Exit gate (all must pass):

CLI runs on a tiny slice (2–3 instances) and produces trajectory artifacts.

CPU stays under 80%, no crashes.

i1 — Working slice (weekend-scale)

Outcome: reproducible results on 6–8 very easy Lite/dev instances across 6 models (Chutes) with observable trajectories and a clear spread vs. a no-patch baseline.

Instances: SWE-bench Lite, dev split, pick 6–8 very easy items. Pin the exact instance_ids to a file.

Models (Chutes only):
Qwen/Qwen3-Coder-480B-A35B-Instruct-FP8,
Qwen/Qwen3-Coder-30B-A3B-Instruct,
moonshotai/Kimi-K2-Instruct-0905,
moonshotai/Kimi-K2-Instruct-75k,
zai-org/GLM-4.5-FP8,
zai-org/GLM-4.5-Air.
Policy: if unavailable/renamed → skip & report.

Budgets: attempts K=2 per instance; 90s per attempt target; raise only with evidence.

Concurrency: predictions/jobs up to 8; evaluator workers start at 4.

Artifacts: per-instance trajectories; per-run manifest; predictions file(s).

Exit gates:

Best model with much higher pass rate than no-patch baseline on the pinned set. We want this pass_rate gap to be at least 50%.

Malformed-patch & path-not-found error classes are rare (SWE-agent handles editing).

Re-running batch on same slice reproduces outcomes within normal variance.

i2 — Scale models + multi-attempt + Leaderboard v1

Outcome: broader model coverage (Chutes + OpenRouter), multi-attempt enabled, leaderboard with pass@1/pass@K and operational metrics.

Add multi-attempt policy (keep default K=2; allow K=3 where justified).

Add models (see PRD §5) from both Chutes and OpenRouter.

Enable targeted test runs (fast checks) inside SWE-agent config where appropriate.

Metrics/leaderboard v1: pass@1, pass@K, wall-time per model, attempts used, run-fail rate. (Tokens/cost deferred to i4.)

Consider raising evaluator workers to 6–8 if CPU <80% and I/O is stable.

Exit gates:

At least 8–10 models produce results.

Leaderboard shows a non-trivial spread; runs are reproducible.

i3 — Broader difficulty (multi-patch + NumPy/Pandas)

Outcome: total 15–20 tasks mixing easy + medium difficulty; Shell-like editing by SWE-agent remains default; longer timeouts only where proven necessary.

Keep the 6–8 easy items; add 6–8 medium multi-patch tasks; add 3–4 NumPy/Pandas-leaning tasks.

Increase attempt timeout only per-instance if evidence shows insufficiency (e.g., to 180–300s).

Leaderboard v2: same as v1 but across ~15–20 models and tasks; include per-repo breakdown.

i4 — Token & cost accounting + latency

Outcome: standardized token counts, USD cost, P50/P90/P99 latency added to leaderboard.

Token priority: provider-reported → official tokenizer → documented approximation.

Cost = (prompt $/1K * input tokens + output $/1K * output tokens).

Validate token/cost on a small sample vs. provider dashboards.

Leaderboard v3: v2 + tokens, cost, latency.

2) Target repo layout (no code, just structure)
/ (repo root)
  docs/
    plan.md                  # this file
    prd.md                   # the PRD
  config/
    sweagent.yaml            # swe-agent runtime config (models, attempts, workers)
    instances_i1.yaml        # pinned instance_ids for i1
    instances_i3.yaml        # expanded set for i3
    leaderboard_columns.yaml # which metrics to emit in each iteration
  runs/                      # outputs per run_id (immutable)
  predictions/               # predictions files per model/batch
  secrets/
    credentials.txt          # gitignored; API keys (KEY=...)
  tools/
    env.sh                   # helper to export keys from credentials.txt
  README.md                  # runbook for operators

3) Operational runbook (per iteration)

Prepare env: install SWE-agent; verify CLI works; record versions in run manifest.

Load secrets: source tools/env.sh to export keys from secrets/credentials.txt.

Select instances: generate and commit pinned lists (i1, i3).

Configure models: in config/sweagent.yaml, list model endpoints; set timeouts, attempts, and workers as per iteration.

Run batch: execute SWE-agent on the pinned slice. Keep run outputs in runs/<run_id>/.

Evaluate: run the official SWE-bench evaluator on predictions to compute scores.

Aggregate: write/update leaderboard.csv (columns per iteration).

QA gates: apply exit gates before moving to the next iteration.

4) Observability & traceability

Keep trajectory artifacts, prompts, tool calls, durations, exit codes.

Store dataset revision, SWE-agent version, evaluator version.

Every leaderboard cell must be traceable to a run_id and artifacts.

5) Risks & mitigations

Provider API changes: adapters log and skip unavailable models; report clearly.

Long setup times: start with Lite/dev; small slices; short timeouts; raise gradually.

Non-determinism: pin instance IDs; keep seeds/temps constant; document variance bands.

6) Deliverables by iteration

i0: working CLI smoke on 2–3 instances, run manifest.

i1: pinned 6–8 instances; predictions per model; evaluator outputs; validation memo; leaderboard v0.

i2: multi-attempt enabled; expanded model set; leaderboard v1.

i3: 15–20 tasks + per-repo breakdown; leaderboard v2.

i4: tokens/cost/latency validated; leaderboard v3.