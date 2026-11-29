<p align="center">
  <img src="https://img.shields.io/badge/Metamorph-Recursive%20Agent%20Harnessing-0f172a?style=for-the-badge" alt="Metamorph" />
</p>

<p align="center">
  <strong>Evolve the system around the model — not the weights.</strong><br/>
  A Java implementation of budgeted <em>Propose → Probe → Compose</em> recursive harnessing for an open world.
</p>

<p align="center">
  <a href="https://github.com/linuslin-cto/Metamorph/stargazers"><img src="https://img.shields.io/github/stars/linuslin-cto/Metamorph?style=flat-square&logo=github" alt="Stars" /></a>
  <a href="https://openjdk.org/"><img src="https://img.shields.io/badge/Java-21+-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" /></a>
  <a href="https://maven.apache.org/"><img src="https://img.shields.io/badge/Maven-3.9+-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square" alt="License" /></a>
  <a href="docs/EVAL.md"><img src="https://img.shields.io/badge/offline%20eval-PASS%20%2F%20100-2f9e44?style=flat-square" alt="Eval" /></a>
  <a href="https://arxiv.org/abs/2610.14224"><img src="https://img.shields.io/badge/paper-arXiv%3A2610.14224-b31b1b?style=flat-square" alt="Paper" /></a>
</p>

<p align="center">
  <a href="README.md"><b>English</b></a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

---

## Why Metamorph?

Most agent stacks ship a **fixed prompt + tool surface**, score once, and call it a day.  
Open-world work does not stay still — tasks drift, domains shift, and graders rarely ride along in context.

**Metamorph** asks a harder question:

> Can the *execution environment* improve itself across tasks while model weights stay frozen?

It treats the **harness** — prompts, guardrails, memory, tools, skills, scripts, plugins — as an evolvable artifact. Each task runs a budgeted **Propose → Probe → Compose** loop; successful harnesses and evidence-backed lessons land in a domain **Library** for the next job.

| | |
|---|---|
| Coordinates | `com.metamorph:metamorph` |
| Repository | https://github.com/linuslin-cto/Metamorph |
| Offline demo | **No API keys required** |
| Config prefix | `METAMORPH_*` |
| Method paper | [Harness² · arXiv:2610.14224](https://arxiv.org/abs/2610.14224) |

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/▶%20Quick%20start-offline%20in%20minutes-111827?style=for-the-badge" alt="Quick start" /></a>
</p>

---

## Contents

- [Why Metamorph?](#why-metamorph)
- [Highlights](#highlights)
- [Architecture](#architecture)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [CLI](#cli)
- [Evaluation](#evaluation)
- [Benchmarks](#benchmarks)
- [Configuration](#configuration)
- [Project layout](#project-layout)
- [Internationalization](#internationalization)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)
- [Citation](#citation)

---

## Highlights

| Capability | What you get |
|---|---|
| **Self-evolving loop** | Propose–Probe–Compose with explicit `R=4k` / `P=3k` ledgers |
| **Dual recursion** | `agg` (parallel explore) · `seq` (sequential refine) |
| **Experience library** | Cross-task retention inside a domain |
| **Offline-first** | Deterministic improver + real script execution — zero cloud required |
| **Scorecard CLI** | Regenerable Markdown / JSON eval (`metamorph eval`) |
| **Substrate surfaces** | OpenCode / Codex tree specs & trajectory renderers |
| **Benchmark adapters** | Demo ✅ · LAB / JobBench / WorkBuddy skeletons |
| **i18n docs** | EN · zh-CN · ja · ko · es · fr · de |

---

## Architecture

Two recursion levels, one frozen model:

```mermaid
flowchart TB
  subgraph Task["Task-level recursion"]
    direction LR
    B[Base harness] --> PPC
    subgraph PPC["Propose → Probe → Compose"]
      P1[Propose edits]
      P2[Probe rollouts]
      P3[Compose refined harness]
      P1 --> P2 --> P3
    end
    PPC --> SEL[Selection]
  end

  subgraph Harnessing["Harnessing-level recursion"]
    LIB[(Domain Library)]
    REF[Reflection / lessons]
  end

  SEL --> REF
  REF --> LIB
  LIB -.->|next tasks| B
  SEL --> JUDGE[Judge → Report]
```

**Package map** (method vs executor vs bench stay separated — scores never leak into improver context):

```mermaid
flowchart LR
  CLI[cli] --> CORE[core.*]
  CORE --> DEMO[demo]
  CORE --> SUB[substrate]
  CORE --> BENCH[benchmarks.*]
  CORE --> EVAL[eval / judge / report]
  SUB --> OC[OpenCode surface]
  SUB --> CX[Codex surface]
  BENCH --> LAB[LAB]
  BENCH --> JB[JobBench]
  BENCH --> WB[WorkBuddy]
```

| Layer | Package | Role |
|-------|---------|------|
| Recursion | `core.recursion` | Propose–Probe–Compose stages |
| Schedule | `core.schedule` | Domain sweep, namespaces, ledgers |
| Library | `core.library` | Experience retention |
| Selection | `core.selection` | Choose anonymized finals |
| Judge / Report / Eval | `core.judge` · `report` · `eval` | Scoring pipeline |
| Tree / Context | `core.tree` · `context` | Harness I/O + leak tripwires |
| Demo | `demo` | Deterministic offline cell |
| Substrates | `substrate` | OpenCode / Codex surfaces |
| Benchmarks | `benchmarks.*` | LAB / JB / WB adapters |

Eight editable harness surfaces: **system prompt · guardrails · memory · tool guidance · subagents · skills · scripts · plugins**.

---

## How it works

1. **Propose** — edit the harness under improvement budget **P**
2. **Probe** — execute candidates under rollout budget **R**
3. **Compose** — accept or reject via `acceptTree`
4. **Library** — keep evidence-backed lessons for later tasks
5. **Judge / Report** — grade selections into mode×k figures

**Budgets (paper identity):** `R = 4k` rollouts, `P = 3k` improvement stages per mode.  
**Modes:** `agg` (parallel) · `seq` (sequential).

> At `k=1`, parallel and sequential follow the same procedure — any score gap is a **noise floor**, not an effect. Gains at `k≥2` must clear that floor.

Contrastive refinement compares *behaviors* of different harnesses on the same task — without peeking at graders, rubrics, or ground truth during improvement.

---

## Requirements

- **JDK 21+**
- **Maven 3.9+**
- **Python 3** (Demo script executor only)

---

## Quick start

```bash
git clone https://github.com/linuslin-cto/Metamorph.git
cd Metamorph

# Full test suite (includes self-evolution scorecard)
mvn test

# Preflight
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="check --bench demo"

# Offline Propose–Probe–Compose (no API keys)
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="demo --output runs/demo --k 2"

# Regenerate evaluation scorecard
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="eval --output runs/eval --k 1 --report docs/EVAL.md --json docs/eval-scorecard.json"
```

Latest offline contract: **[`docs/EVAL.md`](docs/EVAL.md)** → **PASS / 100**.

---

## CLI

Entry point: `com.metamorph.cli.MetamorphMain`

```bash
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="<command> [options...]"
```

| Command | Description |
|---------|-------------|
| `demo --output <dir> [--k N]` | Offline Propose–Probe–Compose (+ optional judge/report) |
| `eval [--output dir] [--k N]` | Self-evolution scorecard → Markdown/JSON |
| `check [--bench demo\|lab\|jb\|cx\|wb]` | Preflight for a bench / Codex surface |
| `judge --ns-dir <path>` | Score selections → `judged.json` |
| `report --ns-dir <path>` | Print mode×k summaries |
| `bridge ...` | Write Codex bridge files (does not start LiteLLM) |
| `setup <jb\|lab\|wb>` | Dry-run install plan for pinned upstreams |

---

## Evaluation

Offline scorecard dimensions aligned with the paper-style figure pipeline:

| ID | Meaning |
|----|---------|
| `base_fails` | Stock harness fails (room to evolve) |
| `sweep_complete` | Domain sweep finishes cleanly |
| `budget_identity` | Ledgers report `R=4k`, `P=3k` |
| `evolved_passes` | Selected runs pass after evolution |
| `self_evolution_lift` | Base fail → evolved pass |
| `library_retention` | Library keeps cross-task material |
| `judge_report` | Judge→Report mean ≥ 99% |
| `dual_modes` | Both `agg` and `seq` graded |
| `noise_floor_k1` / `modes_clear_at_k` | k=1 floor vs k≥2 clear-bar |

```bash
mvn -q test -Dtest=SelfEvolutionTest,EvalScorecardTest
```

Machine-readable snapshot: [`docs/eval-scorecard.json`](docs/eval-scorecard.json)

---

## Benchmarks

| Adapter | Offline status | Notes |
|---------|----------------|-------|
| **Demo** | ✅ Full | Deterministic improver; self-evolution proof |
| **LAB** | Skeleton | Nested deliverables; execute needs upstream pin |
| **JobBench** | Skeleton | Isolation, staging, exit notes, rubric quarantine |
| **WorkBuddy** | Skeleton | Verifier score precedence, Jinja check |

Live executors (bun / containers / pinned judges) stay off the default offline path. Use `setup --dry-run` to inspect a full install plan.

---

## Configuration

Shell env overrides `.env`. Prefix: **`METAMORPH_`**.

| Variable | Purpose |
|----------|---------|
| `METAMORPH_IMPROVER_MODEL` | Improver model id |
| `METAMORPH_SOLVER_MODEL` | Solver fallback |
| `METAMORPH_CODEX_BASE_URL` | Codex Responses base URL |
| `METAMORPH_CODEX_API_KEY` | Codex auth |
| `METAMORPH_CODEX_CONTAINER_URL` | Container-reachable bridge |
| `METAMORPH_RUNS_DIR` | Override runs root |
| `METAMORPH_PROPOSER_CONCURRENCY` | Proposer concurrency |

Secrets listed in `Config.SCRUB_ENV` are stripped from child process environments.

---

## Project layout

```
Metamorph/
├── README.md · README.<locale>.md   # multi-language entry docs
├── CONTRIBUTING.md
├── LICENSE
├── docs/
│   ├── i18n.md                      # language policy
│   ├── EVAL.md                      # latest scorecard
│   └── eval-scorecard.json
└── src/main/java/com/metamorph/
    ├── cli/                         # subcommands
    ├── core/                        # method core
    ├── demo/                        # offline demo
    ├── benchmarks/                  # lab / jb / wb
    ├── substrate/                   # OpenCode / Codex
    └── install/                     # third_party checklist
```

---

## Internationalization

| Locale | File |
|--------|------|
| English (default) | [`README.md`](README.md) |
| 简体中文 | [`README.zh-CN.md`](README.zh-CN.md) |
| 日本語 | [`README.ja.md`](README.ja.md) |
| 한국어 | [`README.ko.md`](README.ko.md) |
| Español | [`README.es.md`](README.es.md) |
| Français | [`README.fr.md`](README.fr.md) |
| Deutsch | [`README.de.md`](README.de.md) |

Policy & contribution rules: [`docs/i18n.md`](docs/i18n.md).  
Identifiers, CLI flags, and env vars stay English in every locale.

---

## Documentation

| Doc | Description |
|-----|-------------|
| [Evaluation scorecard](docs/EVAL.md) | Self-evolution PASS/FAIL report |
| [i18n guide](docs/i18n.md) | Language conventions |
| [Contributing](CONTRIBUTING.md) | PR checklist |
| [Eval service](https://github.com/linuslin-cto/metamorph-eval-service) | Optional standalone Python main-table API |

---

## Contributing

1. Run `mvn test` before opening a PR  
2. When changing user-facing CLI / eval semantics, update **all shipped README locales**  
3. Regenerate `docs/EVAL.md` if scorecard dimensions change  

Full checklist: [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).  
Third-party benchmarks and pins, when present, retain their upstream licenses.

---

## Citation

Metamorph implements the Propose–Probe–Compose recursive harnessing method. If you use this work in research, please cite:

```bibtex
@article{xu2026harness2,
  title   = {Harness$^2$: Recursive Agent Harnessing for an Open World},
  author  = {Xu, Ruiyao and Chen, Yanfei and CuiZhu, Zhongying and Dalvi Mishra, Bhavana and Ming, Yifei and Yu, Han and Han, Rujun and Lee, Chen-Yu and Pfister, Tomas},
  journal = {arXiv preprint arXiv:2610.14224},
  year    = {2026},
  url     = {https://arxiv.org/abs/2610.14224}
}
```

---

<p align="center">
  <b>Metamorph</b> — evolve the harness, keep the model fixed.<br/>
  <sub>If this helps your research or product, a ⭐ is the nicest thank-you.</sub>
</p>
