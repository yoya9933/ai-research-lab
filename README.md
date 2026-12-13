# AI Research Lab

A **chat-first, API-free** workflow and evaluation toolkit for AI-assisted debugging.

ChatGPT works on one bug at a time, GitHub records each hypothesis and patch, and Python's standard library grades reproducible cases. **Runs with a chat model plus Python's standard library — zero API cost.**

## 成果摘要（給對外讀者）

這個專案以「聊天模型修一個 bug、GitHub 記錄假設與 patch、Python 標準函式庫以可重現案例評分」的方式，量測 AI 輔助除錯的正確性與可追溯性，模型成本為零。目前要點：

- **可重現評分**：baseline / reference / attempt 皆可離線重跑，`--require-all-pass` 讓 CI 驗證修復結果；比較工具逐案列出修好、退步與錯誤型態改變的案例，regression 一目了然。
- **完整紀錄**：每次嘗試的假設、patch 與評分結果都記錄在 GitHub，修復歷程可追溯、可重跑。
- **外部案例**：包含 Exercism 練習（29 個上游測試）與真實第三方 bug（humanize）的歷史重現，皆固定版本、可離線驗證。

## Quick start

Requires Python 3.10+:

```bash
python -m unittest discover -s tests -v
python -m lab evaluate --module lab.buggy --output results/baseline.json
python -m lab evaluate --module lab.solutions --output results/reference.json --require-all-pass
python -m lab evaluate --module lab.attempt_001 --output results/attempt_001.json
```

The baseline ships with seeded defects for grading. `--require-all-pass` returns exit status 1 if any case fails, so CI enforces successful repairs. `lab.solutions` is the reference answer key for comparison. Generated results are excluded from Git by default.

## Chat-first research workflow

1. Choose one function from `lab/buggy.py`; read its cases in `lab/cases.py`. **Read `lab/solutions.py` after completing your attempt.**
2. Write a prediction, root-cause hypothesis, and intended fix in a new experiment Markdown file.
3. Create a candidate module with the same function names and evaluate it:
   ```bash
   python -m lab evaluate --module lab.candidate --output results/attempt.json
   ```
4. Compare outcomes and retain both successes and failures in the research log.
5. Open a GitHub PR with code changes, tests and evidence.

The [first recorded repair](experiments/001-debugging.md) demonstrates the full workflow end to end: hypothesis, patch, evaluation and recorded evidence.

**Security:** `--module` imports and executes Python code in the current process, so evaluate trusted local modules.

## What this project measures

This lab measures repair correctness on a fixed test suite and records reproducible repair attempts: each hypothesis, patch and score is versioned in GitHub and can be re-run offline. The comparator tracks fixed, regressed and changed-failure cases per attempt, and CI gates enforce passing repairs with `--require-all-pass`.

Read the [research goal and success gates](docs/RESEARCH_GOAL.md), [versioned strategy memory](docs/STRATEGY_MEMORY.md), [experiment protocol](docs/PROTOCOL.md), [roadmap](docs/ROADMAP.md), and [contributor rules](AGENTS.md).

For third-party defects, see the [real-world evidence ledger](docs/REAL_WORLD_CASES.md)
for pinned sources, upstream acceptance status and exact local test evidence.

## Post-commit follow-up

Use `--suite followup` to grade 20 additional cases introduced after the first candidate was committed. Read [experiment 002](experiments/002-followup.md) for the precise provenance of these follow-up cases.

## Compare attempts with full regression tracking

```bash
python -m lab evaluate --module lab.buggy --output results/baseline.json
python -m lab evaluate --module lab.attempt_001 --output results/attempt.json
python -m lab.report results/baseline.json results/attempt.json --output results/comparison.json --fail-on-regression
```

The comparison displays score changes, cases fixed and cases regressed.
The optional JSON summary preserves each fixed/regressed case's task,
input, expected output and both actual/error outcomes. It separately
lists `changed_failures`: cases whose wrong value or error changed
between versions, tracked as their own category alongside repairs and
regressions. The same JSON also includes `outcome_counts` (passed, wrong
wrong output, and recorded error) for both versions; these
sum to the original case count. The `by_task` section groups total
cases, baseline/candidate passes, fixes, regressions and changed
failures under each **task label**.
The comparator validates that both reports use the same suite, inputs,
expected values and consistent totals before writing output, and refuses
an `--output` path that would overwrite either input report (including
symlink or hard-link aliases). Use `--fail-on-regression` when a
downstream CI job must reject a candidate that breaks any previously
passing case; it exits with status 1 **after** printing counts and
writing any requested JSON evidence. Every saved comparison includes
SHA-256 digests of **both exact original input files** (`input_sha256`),
including when a regression gate exits nonzero, so the inputs used for
an audit can be matched byte-for-byte.
GitHub Actions stores the three comparisons and their six original
public-test input reports in a short-lived `scored-comparisons` Artifact
(7-day retention), so a reviewer can verify each comparison's input
digests and case-level evidence from the same CI run. The tool supports
the lab/Exercism evaluator report format.

## Deterministic property tests

Run `python -m unittest discover -s tests -v` to check 411 additional input combinations for the three fixed functions using math or specification-based oracles. See [experiment 003](experiments/003-properties.md).

## Externally authored exercise benchmark (v0.2)

The [pinned Exercism Python corpus](benchmarks/exercism/README.md) includes three MIT-licensed practice exercises and **29 original upstream tests**. It runs fully offline using `unittest` and plugs into the existing `lab.report` comparator. See the [provenance notes](experiments/004-external-intake.md).

### Chat-authored external attempt

The first external exercise completion is in `benchmarks/exercism/attempt_001/`. Reproduce 29 pinned, public upstream tests and compare to the incomplete upstream starter:

```bash
python -m benchmarks.exercism.runner starter --output results/exercism-starter.json
python -m benchmarks.exercism.runner attempt_001 --output results/exercism-attempt.json --require-all-pass
python -m lab.report results/exercism-starter.json results/exercism-attempt.json
```

See [experiment 005](experiments/005-external-chat-attempt.md) for the recorded attempt and its evidence.

## Pre-registered second trial

The [second exercise trial](benchmarks/exercism/trial_002/README.md) contains three candidates committed **before** the external upstream test files are fetched — a pre-registered, exposure-controlled design. The chronology is recorded in [experiment 006](experiments/006-pretest-candidate.md).

The second trial's [original 44 upstream tests](experiments/007-postfreeze-upstream-tests.md) were imported *after* candidate commit `f714ff6`, freezing the candidate before grading. Run the `starter_002` and `attempt_002` tracks to compare results against the frozen candidate.

## Real-world bug reproduction

A [historical, independently reported humanize bug](benchmarks/bugs/humanize_30/README.md) is pinned to its **pre-fix upstream commit**. The code is vendored under MIT terms so CI reproduces the reporter's output fully offline:

```bash
python -m benchmarks.bugs.humanize_30.reproduce
```

To try the [minimal candidate repair](experiments/009-historical-humanize-repair.md) against the preserved original snapshot:

```bash
python -m benchmarks.bugs.humanize_30.reproduce --candidate
```
