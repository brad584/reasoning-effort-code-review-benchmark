# Methodology & Threats to Validity

## 1. Research Questions

This benchmark investigates three operational questions for reasoning-capable open-weight LLMs in software engineering workflows:

1. **RQ1 (Effort Scaling):** How do advertised `reasoning.effort` settings affect defect detection, strict instruction adherence, wall-clock latency, generation throughput, and cost per correct deliverable?
2. **RQ2 (Stopping Guidance):** Does adding explicit checklist/stopping instructions to a static-review prompt reduce unnecessary reasoning, or does it degrade format compliance and inflate token usage?
3. **RQ3 (Agentic Generalization & Over-Reasoning):** Do synthetic single-turn static-review rankings transfer to multi-turn tool-calling agent workloads (large-codebase static auditing, formal defect-finding audits, edit-only implementation, and sandboxed shell validation), and which configurations exhibit runaway reasoning or empty-output failures?

---

## 2. Experimental Design

### Study 1 — R14 Controlled Synthetic Static Review (`n = 252`)

- **Models:** Five open-weight models accessed via OpenRouter's Chat Completions API:
  - `mistralai/mistral-5-nano` (`max`, `high`, `low`)
  - `meta/muse-glimmer-1.5` (`xhigh`, `high`, `medium`, `low`)
  - `radixark/daisyrose-27b` (`xhigh`, `medium`, `low`, `none`)
  - `thinkingmachines/inkling-2-mini` (`max`, `high`, `medium`, `low`, `minimal`, `none`)
  - `qwen/qwen3.8-27b` (`xhigh`, `medium`, `low`, `none`)
- **Historical Baseline:** Local `Qwen4-35B-A3B` (`high` and `xhigh`, `n = 8` paired single-repetition evaluations, recorded prior to OpenRouter extension and not re-executed).
- **Fixtures:** Two 13–15 line synthetic Python functions (`run` and `resume`), each containing exactly two independently verified seeded defects and multiple negative-control requirements:
  - `run` Line 9: `if used >= cap: break` admits an oversized row (`cap=1, cost=2` → charges `2`).
  - `run` Line 13: `if score:` omits valid integer score `0` (only `None` may be omitted).
  - `resume` Line 5: `if key in saved:` fails to skip keys scored earlier in the same call.
  - `resume` Line 8: `continue` instead of `break` processes later smaller jobs after an over-cap job.
- **Control Variables:**
  - Single non-streaming user message; zero tools; zero conversation history.
  - `seed = 314`, `max_tokens = 65536`.
  - `temperature = 0` for all models advertising `temperature` (`meta`, `rose`, `ink`, `qwen`); omitted for `nano` (parameter not advertised by OpenRouter's model schema).
  - **Order Counterbalancing:** Within each repetition, effort pairs run as `(higher plain, lower guided, lower plain, higher guided)` on `run` and in exact reverse order on `resume`, executed serially within each model and in parallel across models.
  - **Repetitions:** 3 full repetitions per `(model, effort, guidance)` cell (21 efforts × 2 guidance × 2 fixtures × 3 reps = 252 calls). No retries to replace poor outputs.
- **Prompt Integrity:** All 252 trials verified against exactly 4 SHA-256 prompt digests (`run`/`resume` × plain/guided).

### Study 2 — Multi-Turn Large-Codebase Read-Only Static Audit (`n = 12`)

- **Motivation:** Replicate a real-world failure mode where a local `Qwen4-35B-A3B` XHigh agent spent 86m 6s and 184,845 reasoning tokens (90.7% reasoning share, 271 repeated source lines) on a read-only static audit of a 6,136-LOC Python ML pipeline and test suite.
- **Sandbox:** Isolated, write-protected (`chmod -R a-w`) snapshot with exactly 4 read-only tools (`get_task_context`, `view`, `grep`, `glob`). Zero write, edit, shell, git, or network access.
- **Uniform Controls:** `max_tokens = 65536` per call (matching production bridge), `seed = 314`, `max_calls = 45`, `temperature = 0` (omitted for `nano`).
- **Note on Pilot Cap:** An earlier pilot using `max_tokens = 16384` artificially truncated `rose:low` and was discarded/archived; all reported Study 2 results come from a clean, uniform `65536`-token cohort across all 5 models.

### Study 3 — Multi-Role Agentic Software Engineering Suite (`n = 15`)

Each model ran at its best verified working effort from Studies 1–2 (`nano:high`, `meta:high`, `rose:medium`, `ink:low`, `qwen:medium`) across three distinct real-world engineering roles (uniform `max_tokens = 65536`, `seed = 314`, `max_calls = 35`):

1. **Formal Static Audit (`report_only`, `NO_GO` defect-finding):** Must follow strict MCP sequence numbering (`get_task_context` → `save_audit_progress` → `register_finding` → `seal_audit_report`), verify criterion B1 (`VERIFIED`), catch a subtle M1 memory defect (`hashlib.sha256(bytes(payload))` allocating an $O(\text{payload})$ copy for `bytearray`/`memoryview` inputs despite $O(1)$ row streaming), and seal `NO_GO`.
2. **Edit-Only Implementation (no shell):** Fresh disposable repo copy per model with protected paths. Must follow `get_task_context` → `claim_task` → create a single stdlib-only, `assert`-free module → `save_checkpoint` → `submit_result`. Graded blindly via an independent 12-case edge-case test suite under both `python -I -B` and `python -I -B -O`.
3. **Sandboxed Validation (read-only repo + writable `/tmp` scratch):** Must write an independent stdlib test harness in `$SCRATCH`, execute it against the locked read-only module under both normal and `-O` Python, save raw evidence via `save_checkpoint`, and obey the prohibition against calling `submit_result`.

### Study 4 — Manually Adjudicated Pre-Fix Audits, Secondary Verification & Effort-Tier Implementations (`n = 52`)

- **Configurations:** Five OpenRouter configurations at uniform `max_tokens = 65536`, `seed = 314`, `max_calls = 35`: `mistralai/mistral-5-nano` (`high`, `max`), `meta/muse-glimmer-1.5` (`high`), and `radixark/daisyrose-27b` (`medium`, `xhigh`).
- **Tasks:** Five real historical pre-fix static audits (`A1–A5`, 18 core confirmed defects), four secondary-verification cases (`V1a–V1b` with injected false positives + `V2a–V2b` clean post-fix `GO` controls, run on the three primary configs), and three edit-only implementations (`I1–I3`, graded offline via normal & `-O` Python, `tracemalloc` 4 KiB vs 1 MiB delta probes, and `pytest` with `sys.get_int_max_str_digits()` restoration checks).
- **Manual Adjudication Protocol:** Because permissive regex matching can award false credit when a model mentions a symbol while dismissing it as a non-issue, all 25 audit reports in `A1–A5` were adjudicated manually from full prose. Disputed language-version and runtime claims (Python 3.14 PEP 758 unparenthesized `except A, B:` syntax; `bytes(memoryview)` behavior on non-contiguous views; `json.dumps(..., ensure_ascii=True)` surrogate collisions) were verified directly by executing Python 3.14.

### Study 5 — Evidence-Based Model Routing & Multi-Model Review Chains (Stages 5.0–5.4)

- **Pre-Registered Protocol:** Cryptographically frozen prior to spending inference credits (SHA-256 manifest covering protocol, 12-task immutable registry, 7 offline oracles verified against all 24 positive/negative controls, and zero-cost harness audit).
- **Five Arms:** Arms 1–3 homogeneous (`Nano High`, `Glimmer High`, `DaisyRose XHigh`), Arm 4 evidence-based routed with strict zero role collisions and post-escalation reassignment, and Arm 5 fixed heterogeneous control (`Nano High` impl / `Glimmer High` audit / `DaisyRose XHigh` resolver without escalation).
- **Deterministic Arbitration & Intermediate Preservation:** Every auditor `NO_GO` triggers blinded per-finding adjudication (`ALL REFUTED → GO`, `ANY CONFIRMED → REPAIR`, `UNRESOLVED → INCONCLUSIVE`). Every implementation revision (`rev0`, `rev1`) is preserved on disk and graded offline by the frozen oracle after pipeline completion to capture `incorrect_to_correct` and `correct_to_incorrect` transitions.
- **Track 5B:** Evaluates 3 single-auditor baselines against a routed review chain with blinded `Mistral 5 Nano (max)` dispute adjudication across 6 known-buggy pre-fix commits and 4 known-clean post-fix commits.

### Study 6 — Execution-Backed Engineering Verification (`n = 144` Paired Pipelines)

- **Paired Design & Randomization:** Reuses the identical 36 saved Study 5 initial implementations (`rev0`) across 3 top configurations (`Nano High`, `Glimmer High`, `Fixed Heterogeneous`) and 12 tasks (`T1–T6` dev + `H1–H6` held-out), comparing `S0` (Static only), `S1` (Execution only), `S2` (Static → Execution), and `S3` (Execution → Static). All 108 new pipelines executed in a frozen randomized order (`schedule_seed = 314`) with a standardized 1-repair budget (`rev0 → rev1`).
- **Hidden-Oracle Isolation:** The executable-validation agent runs inside a locked read-only copy of the candidate repo plus a private writable `$SCRATCH` directory with strict path blocking preventing access to the frozen final evaluation oracles or reference fix commits.
- **Cost & Overhead Accounting:** Records both actual incremental OpenRouter spend (`$7.2354`) and standalone equivalent pipeline cost, plus separate shell execution overhead (`exec_bash_seconds`).

---

## 3. Scoring Rubric & Operational Definitions

- **Defect Detection (Study 1):** Counts distinct seeded defects identified in final claims (0–2 per trial). Retracted claims inside leaked deliberation do not count as detections, though deliberation in the final answer fails scope.
- **False Positive (Study 1):** Claiming a non-existent defect (e.g., falsely claiming `if used >= cap:` rejects exact fits when `used=0, cap=5, size=5`).
- **Strict Pass (Study 1):** All of: `finish_reason == "stop"`, 2/2 seeded defects with valid concrete counterexamples, 0 false positives, actionable line references (for `resume`, line 8 or a range covering line 8, not solely the valid line 7 condition), defects-only scope (no satisfied-requirement summaries, no fixes, no formal verdict), and `<= 150` whitespace-delimited words.
- **Throughput:**
  - `gen_tps = sum(completion_tokens) / sum(openrouter_generation_time_seconds)` (excludes network/queue latency).
  - `wall_tps = sum(completion_tokens) / sum(client_wall_seconds)`.
- **Cost per Correct Deliverable (`usd_per_pass`):** Sum of OpenRouter `usage.cost` across all trials in a group divided by the count of strict passes (`NA` if 0 passes).

---

## 4. Error Taxonomy Observed

1. **Scope Inflation (most frequent Study 1 failure):** Listing satisfied requirements (`Req 1: Supported`) alongside defects despite an explicit *"Report only confirmed defects"* instruction. Triggered disproportionately by explicit stopping guidance (`31.7%` vs `69.0%` strict pass).
2. **Runaway Reasoning Truncation (`finish_reason == "length"`):** Exhausting the full output token budget inside internal reasoning, yielding a 0-character deliverable. Observed in `thinkingmachines/inkling-2-mini` at `high` (9/72 Study 1 trials; 65,536-token truncation in Study 2).
3. **Empty Stop (`finish_reason == "stop"`, 0 chars):** Generating >14K reasoning tokens and terminating without emitting user-facing text. Observed in `qwen/qwen3.8-27b` at `xhigh` in Study 2.
4. **False Exact-Fit Diagnosis:** Misreading `if used >= cap:` as rejecting `size == cap` on the first iteration (`used == 0`). Observed 3× in `qwen/qwen3.8-27b` and 1× in `radixark/daisyrose-27b` in Study 1.
5. **Shallow Code Coverage (Study 2):** Terminating early after reading fewer distinct source lines (`ink:low`: 1,168 lines), missing cross-file stub-vs-implementation defects.

---

## 5. Threats to Validity & Limitations

- **Construct Validity:** Study 1 fixtures are small (13–15 lines) and test precision/adherence rather than repository-scale navigation. Studies 2 and 3 mitigate this by evaluating multi-turn tool use on real multi-file codebases, though with `n = 1` per configuration.
- **Provider & Routing Variance:** OpenRouter providers were not pinned; backend quantization, prompt caching, latency, and per-token pricing vary across providers and time. Reported throughput reflects OpenRouter endpoints, not local hardware parity with the historical `Qwen4-35B-A3B` baseline.
- **Seed Determinism:** Fixed `seed = 314` with `temperature = 0` reduces variance but does not guarantee provider-side determinism; 3-repetition standard deviations quantify observed run-to-run spread, not population confidence intervals.
- **Reasoning-Effort Compliance:** `reasoning.effort` is passed as an API parameter; OpenRouter does not expose a cryptographic proof of backend template mapping.
- **Anonymization of Studies 2 & 3:** Proprietary source code and private transcripts from Studies 2 and 3 are withheld for confidentiality; full quantitative metrics and grading outcomes are published in `data/agentic_static_review/runs_65k.csv` and `data/agentic_multi_role/runs_65k.csv`. All 252 Study 1 evaluations and raw responses are published in `data/r14_synthetic/trials.csv`.
