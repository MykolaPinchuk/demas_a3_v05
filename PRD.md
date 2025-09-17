PRD — Product Requirements for SWE-agent–Based SWE-Bench Evaluation

Audience: the coding agent implementing the system.
Scope: exact requirements, constraints, acceptance criteria, and open questions.

1) Problem statement

We need a fast, reliable way to evaluate a catalog of coding models on a curated subset of SWE-bench tasks. The runtime must provide rich repo context and robust editing, and scoring must be performed by the official SWE-bench evaluator to ensure comparability.

2) Goals & non-goals

Goals

Rapid, small-slice iterations that surface meaningful performance differences.

Use SWE-agent for repo-aware editing, observability, and batching.

Use the official SWE-bench evaluator for scoring.

Produce a public-quality leaderboard with clear methodology.

Non-goals (until i4)

Full-corpus SWE-bench runs.

Custom evaluator logic.

Perfect token/cost accounting (deferred to i4).

3) Users & usage

Primary: internal researchers/engineers choosing models/agents.

Usage: run preconfigured batches on pinned instance sets; inspect trajectories; compare leaderboard metrics.

4) Functional requirements

Execution runtime: SWE-agent

Must run via CLI and support batch execution over SWE-bench instances.

Must produce per-instance trajectory artifacts (tool calls, file edits, logs).

Must allow configuring attempts (K), timeouts, worker counts, and model endpoints.

Dataset & selection

Use SWE-bench Lite for i1/i2; expand in i3.

Provide pinned instance lists (instances_i1.yaml, instances_i3.yaml) with exact instance_ids.

Keep dataset revisions recorded in run manifests.

Scoring

Use the official SWE-bench evaluator (no custom scoring).

Accept a predictions file and output canonical metrics (resolution rate, etc.).

Keep all evaluator outputs per run_id immutable under runs/.

Model catalog (must match the user’s list)

i1 (Chutes only):
Qwen/Qwen3-Coder-480B-A35B-Instruct-FP8,
Qwen/Qwen3-Coder-30B-A3B-Instruct,
moonshotai/Kimi-K2-Instruct-0905,
moonshotai/Kimi-K2-Instruct-75k,
zai-org/GLM-4.5-FP8,
zai-org/GLM-4.5-Air.

i2+ (additions):
moonshotai/Kimi-Dev-72B,
deepseek-ai/DeepSeek-V3.1,
deepseek-ai/DeepSeek-V3-0324,
deepseek-ai/DeepSeek-R1-0528,
unsloth/gemma-3-12b-it,
Qwen/Qwen3-Next-80B-A3B-Instruct,
chutesai/Mistral-Small-3.2-24B-Instruct-2506,
Qwen/Qwen3-235B-A22B-Thinking-2507,
OpenRouter: openai/gpt-5-mini, openai/gpt-oss-120b, openai/gpt-oss-20b.

Availability policy: if a model is missing/renamed/unavailable, skip & report (do not fail the run).

Budgets & concurrency

Attempts: default K=2; allow K=3 per-instance if justified by evidence.

Timeouts: start at 90s per attempt; raise only where needed (i3 may use 180–300s for select tasks).

Workers: predictions/jobs up to 8 (raise to 12 if stable); evaluator workers start at 4 (raise to 6–8 later).

CPU cap: sustained ≤ 80% of 16 threads.

Artifacts & data

Trajectories (per instance), run manifest (versions, seeds, dataset rev, model params), predictions (JSONL), evaluator outputs, leaderboard (CSV + Markdown summary).

All artifacts stored under runs/<run_id>/ and predictions/.

Observability

For each attempt: timestamps, durations, tool calls, exit codes, failure reasons.

Ability to trace any leaderboard row back to a run_id and its artifacts.

Security

No outbound network from inside task sandboxes, except what SWE-agent requires for the model API.

Secrets in secrets/credentials.txt (gitignored); loaded at runtime.

Error handling

Partial failures must not abort the whole batch.

Standardized statuses: ok, provider_failed, timeout, eval_error, skipped_unavailable_model.

Token/cost/latency (i4)

Add input/output/total tokens, USD cost, P50/P90/P99 latency.

Validate token/cost on sampled runs.

5) Model integration details

Endpoint style: OpenAI-compatible HTTP where possible; if a model requires a proxy/adapter, document the api_base, model name, and required headers in config/sweagent.yaml.

Per-model params: temperature, max output tokens, seed (determinism), context budget.

Rate limits: backoff/retry on 429/5xx; skip & report after N attempts.

6) Metrics & leaderboard

v1 (i2):

pass@1, pass@K, wall-time per model, attempts used, run-fail rate.

v2 (i3):

v1 + per-repo breakdown, difficulty grouping.

v3 (i4):

v2 + tokens (in/out/total), USD cost, latency P50/P90/P99, cost-per-resolved-instance.

7) Acceptance criteria

i0: working SWE-agent batch on 2–3 Lite/dev instances; artifacts present; CPU <80%.

i1: pinned 6–8 instances; 6 Chutes models run; best model >> no-patch baseline; trajectories readable; evaluator outputs clean and reproducible.

i2: multi-attempt enabled; add models from both providers; leaderboard v1 produced.

i3: 15–20 total tasks (easy + multi-patch + NumPy/Pandas); leaderboard v2 produced.

i4: token/cost/latency validated against samples; leaderboard v3 produced.

8) Constraints & policies

Pin everything: instance IDs, dataset revisions, seeds/temps, SWE-agent + evaluator versions.

Immutable runs: never overwrite runs/<run_id>; new runs get new IDs.

Minimal timeouts: increase strictly with evidence (profiling/telemetry).

Skip & report unavailable models; never block the batch on a single provider.

9) Open questions (agent can proceed with defaults if not specified)

Preferred dataset revision tags (default: latest at build time; record exact revisions).

Do we publish the final leaderboard outside the repo (e.g., Gist/Markdown site)?

Any per-model temperature/seed overrides beyond defaults?

10) Deliverables checklist (what the agent must hand back)

 config/sweagent.yaml with models, attempts, timeouts, workers, and data source for instances.

 config/instances_i1.yaml (6–8 Lite/dev IDs); config/instances_i3.yaml (15–20 expanded IDs).

 secrets/credentials.txt template + tools/env.sh loader (gitignored).

 A repeatable run script or CLI guide that executes i1 end-to-end and writes artifacts under runs/<run_id>/.

 predictions/ JSONL files per model/batch.

 Evaluator outputs per run_id.

 leaderboard.csv (+ Markdown summary) per iteration’s spec.

 A short validation memo for each iteration confirming exit gates.