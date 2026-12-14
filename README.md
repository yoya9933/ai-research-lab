<div align="center">

# 🧪 AI Research Lab

**A chat-first, API-free workflow and evaluation toolkit for reproducible AI-assisted debugging**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Dependencies](https://img.shields.io/badge/Dependencies-Python_Stdlib_Only-2EA44F)](#quick-start)
[![Experiments](https://img.shields.io/badge/Experiments-28_Logged-6E40C9)](experiments/)
[![Tests](https://img.shields.io/badge/Test_Modules-42-007EC6)](tests/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

ChatGPT works on one bug at a time, GitHub records each hypothesis and patch, and Python's standard library grades reproducible cases. **Runs with a chat model plus Python's standard library — zero API cost.**

## 🇹🇼 成果摘要（給對外讀者）

這個專案以「聊天模型修一個 bug、GitHub 記錄假設與 patch、Python 標準函式庫以可重現案例評分」的方式，量測 AI 輔助除錯的正確性與可追溯性，模型成本為零。目前要點：

- **可重現評分**：baseline / reference / attempt 皆可離線重跑，`--require-all-pass` 讓 CI 驗證修復結果；比較工具逐案列出修好、退步與錯誤型態改變的案例，regression 一目了然。
- **完整紀錄**：每次嘗試的假設、patch 與評分結果都記錄在 GitHub（已累積 28 份實驗紀錄與 42 個測試模組），修復歷程可追溯、可重跑。
- **外部案例與真實缺陷**：包含 Exercism 練習（29 個上游測試與預先註冊的 `trial_002`）以及多個真實開源套件（`humanize`、`boltons`、`more_itertools`、`pygments`、`tokenize_rt`）的歷史缺陷重現，皆固定版本、可離線驗證。

---

## ✨ Key Highlights

| Pillar | What It Provides |
| :--- | :--- |
| 💬 **Chat-First, Zero API Cost** | Designed for manual/chat-driven reasoning loops with zero paid model APIs and zero third-party Python dependencies |
| 🔁 **Offline Reproducible Grading** | Deterministic `unittest` & `lab` CLI evaluation with `--require-all-pass` CI gates |
| 🔍 **Full Regression Auditing** | `lab.report` tracks fixes, regressions, `changed_failures`, `outcome_counts`, per-task breakdowns (`by_task`), and exact SHA-256 input digests (`input_sha256`) |
| 📦 **Pinned External & Real-World Corpus** | Vendored Exercism Python suites + pinned pre-fix snapshots of real bugs from `humanize`, `boltons`, `more_itertools`, `pygments`, and `tokenize_rt` |
| 📜 **Pre-Registered Protocols** | Versioned strategy memory, exposure-controlled trials (`trial_002`), and tamper-evident source integrity checks |

---

## 🚀 Quick Start

Requires **Python 3.10+** (standard library only):

```bash
# Run the full test suite (42 test modules)
python -m unittest discover -s tests -v

# Evaluate seeded baseline, reference solutions, and first repair attempt
python -m lab evaluate --module lab.buggy --output results/baseline.json
python -m lab evaluate --module lab.solutions --output results/reference.json --require-all-pass
python -m lab evaluate --module lab.attempt_001 --output results/attempt_001.json
```

The baseline ships with seeded defects for grading. `--require-all-pass` returns exit status 1 if any case fails, so CI enforces successful repairs. `lab.solutions` is the reference answer key for comparison. Generated results are excluded from Git by default.

> [!CAUTION]
> **Security:** `--module` imports and executes Python code in the current process — only evaluate trusted local modules.

---

## 🏗️ Repository Architecture

```text
ai-research-lab/
├── lab/                          # Core evaluator CLI, seeded bugs, cases, solutions & regression comparator
│   ├── __main__.py               # `python -m lab evaluate ...` entrypoint
│   ├── buggy.py / solutions.py   # Seeded baseline and reference answer key
│   ├── cases.py                  # Core & follow-up evaluation cases
│   ├── attempt_001.py            # First chat-authored repair
│   └── report.py                 # Diff & regression comparator with SHA-256 input digests
├── benchmarks/
│   ├── exercism/                 # Pinned Exercism Python corpus (starter, attempt_001, trial_002, runner.py)
│   └── bugs/                     # Pinned real-world open-source bug reproductions (10 cases across 5 libraries)
│       ├── boltons_348 / 479 / 480
│       ├── humanize_30 / 333 / 486
│       ├── more_itertools_1214 / 1342
│       ├── pygments_3190
│       └── tokenize_rt_33
├── experiments/                  # 28 chronological Markdown experiment logs (001–030)
├── docs/                         # Research goal, protocol, strategy memory, roadmap & real-world ledger
├── tests/                        # 42 unittest modules (property tests, runner isolation, source integrity, etc.)
└── AGENTS.md                     # Contributor & agent workflow rules
```

---

## 🔄 Chat-First Research Workflow

1. Choose one function from `lab/buggy.py`; read its cases in `lab/cases.py`. **Read `lab/solutions.py` after completing your attempt.**
2. Write a prediction, root-cause hypothesis, and intended fix in a new experiment Markdown file under `experiments/`.
3. Create a candidate module with the same function names and evaluate it:
   ```bash
   python -m lab evaluate --module lab.candidate --output results/attempt.json
   ```
4. Compare outcomes and retain both successes and failures in the research log.
5. Open a GitHub PR with code changes, tests, and evidence.

The [first recorded repair](experiments/001-debugging.md) demonstrates the full workflow end to end: hypothesis, patch, evaluation, and recorded evidence.

---

## 📊 What This Project Measures

This lab measures repair correctness on a fixed test suite and records reproducible repair attempts: each hypothesis, patch, and score is versioned in GitHub and can be re-run offline. The comparator tracks fixed, regressed, and changed-failure cases per attempt, and CI gates enforce passing repairs with `--require-all-pass`.

### Core Documentation

- [Research goal and success gates](docs/RESEARCH_GOAL.md)
- [Versioned strategy memory](docs/STRATEGY_MEMORY.md)
- [Experiment protocol](docs/PROTOCOL.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributor rules](AGENTS.md)
- [Real-world evidence ledger](docs/REAL_WORLD_CASES.md) — pinned sources, upstream acceptance status, and exact local test evidence for third-party defects

### Post-Commit Follow-Up

Use `--suite followup` to grade 20 additional cases introduced after the first candidate was committed. Read [experiment 002](experiments/002-followup.md) for the precise provenance of these follow-up cases.

---

## 🔍 Compare Attempts with Full Regression Tracking

```bash
python -m lab evaluate --module lab.buggy --output results/baseline.json
python -m lab evaluate --module lab.attempt_001 --output results/attempt.json
python -m lab.report results/baseline.json results/attempt.json --output results/comparison.json --fail-on-regression
```

The comparison displays score changes, cases fixed, and cases regressed:

- **Rich JSON summary**: preserves each fixed/regressed case's task, input, expected output, and both actual/error outcomes.
- **`changed_failures`**: separately tracks cases whose wrong value or error changed between versions alongside repairs and regressions.
- **`outcome_counts` & `by_task`**: records passed, wrong output, and error counts for both versions (summing to the original case count) and groups fixes/regressions under each task label.
- **Safety & integrity**: validates that both reports share the same suite, inputs, expected values, and consistent totals; refuses an `--output` path that would overwrite either input report (including symlink or hard-link aliases).
- **CI gate & audit trail**: `--fail-on-regression` exits with status 1 *after* printing counts and writing JSON evidence. Every saved comparison embeds SHA-256 digests of **both exact original input files** (`input_sha256`), even when exiting nonzero. GitHub Actions retains the three comparisons and six original public-test input reports in a 7-day `scored-comparisons` Artifact. Supports both `lab` and Exercism evaluator report formats.

---

## 🧩 Benchmarks & Real-World Reproductions

### Deterministic Property Tests

Run `python -m unittest discover -s tests -v` to check 411 additional input combinations for the three fixed functions using math or specification-based oracles. See [experiment 003](experiments/003-properties.md).

### Externally Authored Exercise Benchmark (v0.2)

The [pinned Exercism Python corpus](benchmarks/exercism/README.md) includes three MIT-licensed practice exercises and **29 original upstream tests**. It runs fully offline using `unittest` and plugs into `lab.report` (see [provenance notes](experiments/004-external-intake.md)).

Reproduce the first chat-authored external attempt in `benchmarks/exercism/attempt_001/` against the incomplete upstream starter (see [experiment 005](experiments/005-external-chat-attempt.md)):

```bash
python -m benchmarks.exercism.runner starter --output results/exercism-starter.json
python -m benchmarks.exercism.runner attempt_001 --output results/exercism-attempt.json --require-all-pass
python -m lab.report results/exercism-starter.json results/exercism-attempt.json
```

### Pre-Registered Second Trial

The [second exercise trial](benchmarks/exercism/trial_002/README.md) contains three candidates committed **before** the external upstream test files were fetched — a pre-registered, exposure-controlled design (see [experiment 006](experiments/006-pretest-candidate.md)). Its [original 44 upstream tests](experiments/007-postfreeze-upstream-tests.md) were imported *after* candidate commit `f714ff6`, freezing the candidate before grading. Run the `starter_002` and `attempt_002` tracks to compare results against the frozen candidate.

### Real-World Bug Reproductions

Historical, independently reported open-source bugs are pinned to their **pre-fix upstream commits** under `benchmarks/bugs/` (including `humanize`, `boltons`, `more_itertools`, `pygments`, and `tokenize_rt`). For example, to reproduce the pinned [`humanize_30` bug](benchmarks/bugs/humanize_30/README.md) and test the [minimal candidate repair](experiments/009-historical-humanize-repair.md) completely offline:

```bash
python -m benchmarks.bugs.humanize_30.reproduce
python -m benchmarks.bugs.humanize_30.reproduce --candidate
```

---

## 📄 License

Licensed under the [MIT License](LICENSE).
