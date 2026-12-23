# Reasoning-Effort Static Code Review & Multi-Role Agentic Benchmark (R14)

An empirical benchmark evaluating **reasoning-effort controls**, **explicit stopping guidance**, **over-reasoning failure modes**, and **cost per correct deliverable** across five open-weight reasoning models:

- **Mistral 5 Nano** (`mistralai/mistral-5-nano`)
- **Meta Muse Glimmer 1.5** (`meta/muse-glimmer-1.5`)
- **RadixArk DaisyRose-27B** (`radixark/daisyrose-27b`)
- **Inkling 2 Mini** (`thinkingmachines/inkling-2-mini`)
- **Qwen3.8-27B** (`qwen/qwen3.8-27b`)

Compared against a historical local **Qwen4-35B-A3B** baseline across **279 total evaluations** (252 controlled synthetic static-review trials + 12 multi-turn 6,136-LOC static-audit runs + 15 multi-role agentic runs; total OpenRouter spend **$1.13**).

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

## Repository Contents

- [`METHODOLOGY.md`](METHODOLOGY.md) — Full experimental design, scoring rubric, error taxonomy, and threats to validity.
- [`data/r14_synthetic/`](data/r14_synthetic/) — `models.csv`, `arms.csv`, and all 252 raw evaluations in `trials.csv`.
- [`data/agentic_static_review/runs_65k.csv`](data/agentic_static_review/runs_65k.csv) — Uniform 65K multi-turn static-audit measurements.
- [`data/agentic_multi_role/runs_65k.csv`](data/agentic_multi_role/runs_65k.csv) — Uniform 65K multi-role Audit/Implementation/Validation measurements.
- [`figures/`](figures/) — Vector SVG charts.
- [`CITATION.cff`](CITATION.cff) & [`LICENSE`](LICENSE) — MIT License and citation metadata.
