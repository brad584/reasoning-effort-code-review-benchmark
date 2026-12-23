# Reasoning-Effort Static Code Review & Multi-Role Agentic Benchmark (R14)

An empirical benchmark evaluating **reasoning-effort controls**, **explicit stopping guidance**, **over-reasoning failure modes**, and **cost per correct deliverable** across five open-weight reasoning models:

- **Mistral 5 Nano** (`mistralai/mistral-5-nano`)
- **Meta Muse Glimmer 1.5** (`meta/muse-glimmer-1.5`)
- **RadixArk DaisyRose-27B** (`radixark/daisyrose-27b`)
- **Inkling 2 Mini** (`thinkingmachines/inkling-2-mini`)
- **Qwen3.8-27B** (`qwen/qwen3.8-27b`)

Compared against a historical local **Qwen4-35B-A3B** baseline across **440 total role evaluations** (252 synthetic R14 + 12 multi-turn 6,136-LOC static audit + 15 multi-role agentic + 52 manually adjudicated Study 4 + 109 Study 5 routing & review-chain role-runs; total OpenRouter spend **$6.87**).

---

## Key Findings

1. **Explicit stopping guidance backfired.** Adding structured requirement-by-requirement stopping instructions cut strict pass rates in half (**69.0% without guidance vs. 31.7% with guidance**, `n = 252`) because models began enumerating satisfied requirements despite an explicit *"Report only confirmed defects"* constraint.
2. **Low-effort synthetic winners do not automatically scale to large repositories.** `Mistral 5 Nano` (`low` & `high`) and `Meta Muse Glimmer 1.5` (`high`) generalized cleanly from 15-line synthetic fixtures to a 6,136-LOC multi-file audit; `Inkling 2 Mini (low)` excelled on well-scoped structured roles (3/3 passes in 59.8s for $0.003) but skimmed too little code on an open-ended large audit.
3. **High/XHigh reasoning triggers zero-deliverable failures in two models.** Even with a full `65,536`-token per-call output budget, `Inkling 2 Mini (high)` exhausted all 65,536 tokens inside reasoning (`finish=length`, 0-char output), and `Qwen3.8-27B (xhigh)` terminated with an empty final response after 14,685 reasoning tokens.
4. **Best overall cost-adjusted workhorse:** **Mistral 5 Nano (`high`)** achieved 100% defect detection in Study 1, caught the highest-severity cross-file stub defect in Study 2 (59.9s, $0.0078 — ~86× faster than the 86-minute historical Qwen4 baseline), and passed 3/3 roles in Study 3 with zero tool failures ($0.0127 combined).

---

## Study 1: Controlled Synthetic Static Review (R14, `n = 252`)

Two synthetic Python functions (`run` and `resume`), each with 2 independently verified seeded defects, tested across all 21 advertised reasoning levels × 2 guidance conditions × 3 repetitions with counterbalanced fixture ordering.

![Study 1 Model Summary](figures/r14_model_summary.svg)

![Study 1 Stopping Guidance Effect](figures/r14_stopping_guidance.svg)

### Pooled Model Summary (`data/r14_synthetic/models.csv`)

| Model | Defects Detected | False Positives | Strict Pass Rate | Avg. Duration | Gen tok/s | Total Cost |
|---|---:|---:|---:|---:|---:|---:|
| **Meta Muse Glimmer 1.5** | **96/96** | 0 | **85.4%** | 10.82s | 141 | $0.0918 |
| **Mistral 5 Nano** | **72/72** | 0 | 80.6% | **6.15s** | **305** | **$0.0104** |
| RadixArk DaisyRose-27B | 92/96 | 1 | 37.5% | 7.67s | 190 | $0.1728 |
| Qwen3.8-27B | 92/96 | 3 | 35.4% | 8.62s | 148 | $0.0837 |
| Inkling 2 Mini | 126/144 | 0 | 30.6% | 26.76s | 148 | $0.0328 |

*Strict pass requires normal stop, 2/2 defects with valid counterexamples, 0 false positives, actionable line references, defects-only scope, and `<= 150` words. Nine Inkling trials returned empty deliverables (8 `length`, 1 `error`).*

### Best Configuration per Model vs. Historical Qwen4 Baseline (`data/r14_synthetic/arms.csv`)

Mean combined output tokens and duration across one paired (`run` + `resume`) evaluation without stopping guidance (`n = 3` pairs per model; `n = 1` pair for historical Qwen4):

| Model | Effort | Pair Output Tokens | Pair Duration | Strict Passes | Cost / Pass |
|---|---|---:|---:|---:|---:|
| **Mistral 5 Nano** | Low | 1,268 ± 72 | **5.55s ± 1.67s** | **6/6** | $0.000110 |
| **Meta Muse Glimmer 1.5** | Low | **1,015 ± 31** | 7.54s ± 3.10s | **6/6** | $0.000703 |
| RadixArk DaisyRose-27B | Medium | 2,403 ± 34 | 13.73s ± 1.29s | **6/6** | $0.003033 |
| Inkling 2 Mini | Minimal | 1,582 ± 137 | 16.87s ± 2.64s | **6/6** | **$0.000102** |
| Qwen3.8-27B | Low | 1,947 | 12.13s | 4/6 | $0.002056 |
| *Qwen4-35B-A3B (local hist.)* | *High* | *1,742* | *53.78s* | *0/2*\* | *Local* |
| *Qwen4-35B-A3B (local hist.)* | *XHigh* | *2,294* | *70.00s* | *0/2*\* | *Local* |

*\*Historical Qwen4 detected 4/4 defects in both arms but included unsolicited commentary in every response, failing strict scope adherence.*

---

## Study 2: Multi-Turn 6,136-LOC Read-Only Static Audit (`n = 12`)

Isolated, write-protected (`chmod -R a-w`) sandbox with 4 read-only tools (`get_task_context`, `view`, `grep`, `glob`) and uniform **`max_tokens = 65536`** per call (`data/agentic_static_review/runs_65k.csv`).

![Study 2 Agentic Static Review](figures/agentic_static_review.svg)

| Model | Effort | Status | Wall | Calls | Output tok | Reasoning (%) | Distinct Py (Rep) | Primary Stub Defect | Cost |
|---|---|---|---:|---:|---:|---:|---:|:---:|---:|
| *Qwen4-35B-A3B (hist.)* | *XHigh* | *completed* | *5,166s* | *31* | *203,893* | *90.7%* | *1,995 (271)* | *—* | *Local* |
| **Mistral 5 Nano** | low | completed | 37.3s | 10 | 8,017 | 74.6% | 2,717 (3) | ✅ | **$0.0048** |
| **Mistral 5 Nano** | high | completed | 59.9s | 13 | 16,021 | 86.3% | 3,590 (4) | ✅ | **$0.0078** |
| **Meta Muse Glimmer 1.5** | low | completed | 33.5s | 8 | 3,775 | 34.2% | 1,557 (16) | ✅ | $0.0192 |
| **Meta Muse Glimmer 1.5** | high | completed | 80.7s | 10 | 10,111 | 67.9% | 3,205 (28) | ✅ | $0.0393 |
| RadixArk DaisyRose-27B | low | completed | 61.3s | 10 | 9,988 | 59.1% | 3,497 (4) | ❌ | $0.0526 |
| RadixArk DaisyRose-27B | medium | completed | 150.3s | 20 | 24,392 | 87.6% | 3,586 (4) | ✅ | $0.1054 |
| RadixArk DaisyRose-27B | xhigh | completed | 161.6s | 25 | 22,809 | 77.3% | **4,576** (6) | ✅ | $0.1255 |
| Inkling 2 Mini | low | completed | **28.8s** | 11 | **2,267** | **5.0%** | 1,168 (2) | ❌ | **$0.0022** |
| Inkling 2 Mini | high | `finish_length` | 178.2s | 30 | 67,447 | 87.1% | 3,693 (5) | ❌ (0 chars) | $0.0219 |
| Qwen3.8-27B | low | completed | 63.2s | 11 | 7,366 | 47.9% | 3,681 (4) | ❌ | $0.0396 |
| Qwen3.8-27B | medium | completed | 116.0s | 16 | 14,876 | 79.3% | 3,635 (4) | ❌ | $0.0623 |
| Qwen3.8-27B | xhigh | `empty_stop` | 110.1s | 21 | 17,091 | 92.5% | 5,234 (8) | ❌ (0 chars) | $0.0695 |

---

## Study 3: Multi-Role Agentic Software Engineering Suite (`n = 15`)

Three distinct real-world agent roles at each model's best verified effort (`max_tokens = 65536`, `seed = 314`, `data/agentic_multi_role/runs_65k.csv`):
1. **Formal Static Audit (`NO_GO`):** Strict MCP sequence numbering + catching a subtle `bytes(payload)` $O(N)$ memory copy on `bytearray`/`memoryview` inputs.
2. **Edit-Only Implementation (no shell):** Single stdlib-only, `assert`-free Python module, graded blindly on 12 edge cases under both normal Python and `python -O`.
3. **Sandboxed Validation:** Independent stdlib test harness in private `/tmp` scratch against a locked read-only repo under normal and `-O` Python, obeying a prohibition against `submit_result`.

**All 5 models achieved 15/15 strict passes with 0 tool failures (total cost: $0.1922):**

| Model (Effort) | Formal Audit (`NO_GO`) | Edit-Only Impl (12/12 + `-O`) | Sandboxed Validation | Combined Wall | Reasoning Share | Combined Cost |
|---|---|---|---|---:|---:|---:|
| **Inkling 2 Mini (`low`)** | ✅ 17.9s | ✅ 23.4s | ✅ 18.5s | **59.8s** | **28.1%** | **$0.0030** |
| **DaisyRose-27B (`medium`)** | ✅ 46.6s | ✅ 39.5s | ✅ 25.5s | 111.6s | 60.8% | $0.0625 |
| **Meta Muse Glimmer 1.5 (`high`)** | ✅ 55.0s | ✅ 57.2s | ✅ 21.9s | 134.0s | 59.8% | $0.0776 |
| **Mistral 5 Nano (`high`)** | ✅ 68.3s | ✅ 53.3s | ✅ 17.4s | 139.0s | 70.5% | **$0.0127** |
| **Qwen3.8-27B (`medium`)** | ✅ 73.7s | ✅ 41.1s | ✅ 36.7s | 151.5s | 45.2% | $0.0364 |

---

## Study 4: Manually Adjudicated Pre-Fix Audits, Secondary Verification & Effort-Tier Implementations (`n = 52`)

Fifty-two controlled OpenRouter runs (`max_tokens = 65536`, `seed = 314`, zero truncations) across **5 real historical pre-fix static audits (`A1–A5`, 18 core defects)**, **4 secondary-verification tests (`V1a–V2b`: injected FP refutation + post-fix `GO` specificity)**, and **3 edit-only implementations (`I1–I3`, graded offline under normal & `-O` Python, `tracemalloc`, and `pytest`)**. All audit defect classifications were **manually adjudicated from full prose** (zero regex scoring), with disputed Python 3.14 claims verified by execution (`data/study4_adjudicated/runs_65k.csv`, `summary_by_config.csv`).

![Study 4 Cost vs Accuracy](figures/study4_cost_vs_accuracy.svg)

| Configuration | Focused Audits (`A1–A5`, 18 core) | Audit Cost / Defect | Edit-Only Impl (`I1–I3`) | Impl Cost / Pass | Secondary Verif. (`V1–V2`) | 8-Case Wall / Cost |
|---|---:|---:|---:|---:|---:|---:|
| **Mistral 5 Nano (`high`)** | **17/18** (1 FP) | **$0.0030** | 2/3 *(7/7, 9/10, 38/38)* | **$0.0055** | 3/4 *(2/2 FP, 1/2 GO)* | 1,077.65s · **$0.0625** |
| **Mistral 5 Nano (`max`)** | 16/18 (**0 FP**) | $0.0047 | 2/3 *(7/7, 9/10, 42/42)* | $0.0159 | — | 1,828.17s · $0.1076 |
| **Muse Glimmer 1.5 (`high`)** | **18/18** (1 FP) | $0.0100 | 1/3 *(7/7, 9/10, 156/161)* | $0.0824 | **4/4** *(2/2 FP, 2/2 GO)* | **593.68s** · $0.2624 |
| **DaisyRose-27B (`medium`)** | 15/18 (2 FP) | $0.0205 | 2/3 *(7/7, 8/10, 61/61)* | $0.0434 | — | 703.61s · $0.3944 |
| **DaisyRose-27B (`xhigh`)** | 15/18 (1 FP) | $0.0351 | **3/3** *(7/7, **10/10**, 77/77)* | $0.0791 | **4/4** *(6/8 missed, 2/2 GO)* | 1,416.26s · $0.7640 |

### Key Study 4 Takeaways (Cost-Adjusted)
- **Manual adjudication mattered:** Two models (`DaisyRose xhigh`/`medium`, `Mistral high`) falsely flagged valid Python 3.14 PEP 758 `except A, B:` syntax as a `SyntaxError` (`Mistral max` and `Muse Glimmer high` avoided this); `Muse Glimmer high` and `DaisyRose medium` falsely claimed `bytes(memoryview)` raises `TypeError`/`BufferError` on non-contiguous views (it succeeds via an $O(N)$ copy).
- **Effort scaling on DaisyRose:** `xhigh` was genuinely required for **10/10** on `I2` (CPython 2D non-contiguous `memoryview` $O(1)$ hashing) — `medium` dropped to `8/10` and added a second audit FP.
- **Role-specialized OpenRouter routing:** **Mistral 5 Nano (`high`)** delivers the best cost-per-deliverable for routine implementation ($0.0055/pass) and first-pass audits ($0.0030/defect); **Muse Glimmer 1.5 (`high`)** is the fastest, most accurate secondary verifier (4/4 at $0.033/pass, 18/18 focused audit recall); **DaisyRose-27B (`xhigh`)** is justified when escalated to deep multi-file security audits (Study 2 unique HIGH pickle-RCE) or complex low-level CPython/memory implementations (sole 3/3 pass at $0.079/pass).

---

## Study 5 (Stages 5.0–5.4): Evidence-Based Model Routing & Multi-Model Review Chains (`n = 109` role-runs)

Pre-registered, cryptographically frozen protocol comparing **3 homogeneous baselines** (`Arm 1` Nano High, `Arm 2` Glimmer High, `Arm 3` DaisyRose XHigh), **Arm 4 (Evidence-Based Routed with zero role collisions + escalation)**, and **Arm 5 (Fixed Heterogeneous control: `Nano High` impl / `Glimmer High` audit / `DaisyRose XHigh` resolver without escalation)** under uniform `max_tokens = 65536`, `seed = 314`, blinded handoffs, deterministic per-finding `NO_GO` arbitration, and intermediate-revision preservation (`rev0`, `rev1`).

### Track 5A — Closed-Loop `Implement → Audit → (Arbitrate → Repair → Re-Audit)` (`T1–T6`, 72 role-runs, $2.8320)

![Study 5 Routing Efficiency](figures/study5_routing_efficiency.svg)

| Arm | Role Runs | 1st-Pass OK | Verified (`GO` & Oracle OK) | False `GO` | Repairs (`i→c` / `c→i`) | Escaped Sev / Task | Wall Time | Gen Tokens | Cost (USD) | Ver / $ | Ver / Mtok | Ver / hr |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Arm 1 — Homo Nano High** | 18 | 1/6 | 1/6 | 5 | 2 (0 / 0) | 2.33 | 1,804.67s | 477,049 | **$0.1348** | 7.42 | 2.10 | 1.99 |
| **Arm 2 — Homo Glimmer High** | 15 | 1/6 | **2/6** | 4 | 1 (**1** / 0) | **2.00** | 1,550.87s | **117,814** | $0.4549 | 4.40 | **16.98** | 4.64 |
| **Arm 3 — Homo DaisyRose XHigh** | 15 | **2/6** | **2/6** | 4 | 1 (0 / 0) | **2.00** | 2,398.81s | 402,679 | $1.4707 | 1.36 | 4.97 | 3.00 |
| **Arm 4 — Evidence-Based Routed** | 12 | **2/6** | **2/6** | 4 | 0 (0 / 0) | **2.00** | 1,402.30s | 192,697 | $0.6247 | 3.20 | 10.38 | 5.13 |
| **Arm 5 — Fixed Heterogeneous** | **12** | **2/6** | **2/6** | 4 | 0 (0 / 0) | **2.00** | **863.03s** | 154,334 | **$0.1470** | **13.61** | 12.96 | **8.34** |

### Track 5B — Multi-Model Review-Chain Comparison (10 Underlying Commits: 6 Buggy + 4 Clean; 40 Decisions across 37 Unique Role-Runs)

*Actual OpenRouter expenditure: **$0.8087** (30 single-auditor runs = `$0.7656` + 7 `Nano Max` adjudications = `$0.0430`). Standalone equivalent pipeline cost sum across all four rows = **$1.3567** because `R4` reused blinded `R2`/`R3` primary/secondary evaluations (`$0.5480` reused). Overall accuracy: **97.5% (39/40 decisions across 10 commits, not 40 independent tasks)**; individual arm accuracy: **90–100%**.*

| Review Arm | Accuracy | Buggy Recall | Clean Specificity | False `NO_GO` | Escaped | Wall Time | Gen Tokens | Standalone Cost (USD) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **R1 — Single `Mistral 5 Nano (high)`** | **10/10** | **6/6** | **4/4** | **0** | **0** | 559.1s | 151,369 | **$0.0437** |
| **R2 — Single `Muse Glimmer 1.5 (high)`** | **10/10** | **6/6** | **4/4** | **0** | **0** | **440.6s** | **55,467** | $0.2102 |
| **R3 — Single `DaisyRose-27B (xhigh)`** | 9/10 | **6/6** | 3/4 | 1 (`C2`) | **0** | 927.0s | 154,648 | $0.5118 |
| **R4 — Routed Chain (+`Nano Max` Adjudicator)** | **10/10** | **6/6** | **4/4** | **0** *(rescued `C2`)* | **0** | 1,575.1s | 304,128 | $0.5910 |

### Key Study 5 Findings (Stages 5.2–5.4)
- **Critical negative finding (validation architecture vs. model intelligence):** In Track 5A, `8/30` initial implementations passed first-pass and `22/30` failed; static-only auditors missed **18/22 (81.8%)** failing initial revisions on Round 0 (`4` triggered repair; `1` repaired `incorrect_to_correct`, `3` failed Round 1 and were approved as `GO`), yielding **21/30 (70.0%)** final incorrect approvals (`21/25 = 84.0%` across all failing `rev0+rev1` revisions). Yet the exact same models classified **39/40 (97.5%; 90–100% per arm)** historical review decisions correctly in Track 5B. Static review of newly generated near-miss code (`11/12`, `9/10`, `65/66`) cannot substitute for execution-backed validation.
- **Fixed heterogeneous routing (`Arm 5`) won hosted economics & operational speed:** **13.61 ver/$** (**10×** Homogeneous DaisyRose, **4.25×** Arm 4 — 76.5% lower cost than Arm 4 at equal verified count) and **8.34 ver/hr** (**2.8×** faster than Homogeneous DaisyRose). `Arm 2` (`Glimmer High`) achieved the highest token efficiency (**16.98 ver/Mtok**) and produced the sole `incorrect_to_correct` repair (`T3`). *Scope note: neither Arm 4 nor Arm 5 triggered repairs in Stage 5.2 (12 role-runs = 6 implementations + 6 audits), so Stage 5.2 evaluated initial allocation policies while their escalation/arbitration paths remained unexercised.*
- **Dispute adjudication worked as designed:** In Track 5B, `Mistral 5 Nano (max)` caught a factual Python `memoryview` `'c'`-format error in `DaisyRose XHigh`’s `C2` finding, refuted it, and restored `GO` (`10/10`). *(Held-out confirmation set `H1–H6` — Stage 5.5 — in progress.)*

---

## Repository Contents

- [`METHODOLOGY.md`](METHODOLOGY.md) — Full experimental design, manual adjudication protocol, scoring rubric, error taxonomy, and threats to validity.
- [`data/r14_synthetic/`](data/r14_synthetic/) — `models.csv`, `arms.csv`, and all 252 raw evaluations in `trials.csv`.
- [`data/agentic_static_review/runs_65k.csv`](data/agentic_static_review/runs_65k.csv) — Uniform 65K multi-turn static-audit measurements.
- [`data/agentic_multi_role/runs_65k.csv`](data/agentic_multi_role/runs_65k.csv) — Uniform 65K multi-role Audit/Implementation/Validation measurements.
- [`data/study4_adjudicated/`](data/study4_adjudicated/) — All 52 manually adjudicated Study 4 runs (`runs_65k.csv`) and 5-configuration cost-adjusted summary (`summary_by_config.csv`).
- [`data/study5_routing/`](data/study5_routing/) — Study 5 Track 5A dev-set (`track5a_dev_seed314.csv`, `track5a_summary.csv`) and Track 5B review-chain (`track5b_review_chains_seed314.csv`) measurements.
- [`figures/`](figures/) — Vector SVG charts.
- [`CITATION.cff`](CITATION.cff) & [`LICENSE`](LICENSE) — MIT License and citation metadata.
