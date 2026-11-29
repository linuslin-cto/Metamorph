<p align="center">
  <img src="https://img.shields.io/badge/Metamorph-Recursive%20Agent%20Harnessing-0f172a?style=for-the-badge" alt="Metamorph" />
</p>

<p align="center">
  <strong>Entwickeln Sie das System um das Modell — nicht die Gewichte.</strong><br/>
  Java-Implementierung von budgetiertem <em>Propose → Probe → Compose</em> für eine offene Welt.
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
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md"><b>Deutsch</b></a>
</p>

---

## Warum Metamorph?

Die meisten Agent-Stacks liefern einen **festen Prompt + Tool-Oberfläche**, werten einmal und fertig.  
Die offene Welt bleibt nicht stehen — Tasks driften, Domänen wechseln, und Bewerter reisen selten im Kontext mit.

**Metamorph** stellt eine härtere Frage:

> Kann die *Ausführungsumgebung* sich über Tasks hinweg selbst verbessern, während die Modellgewichte eingefroren bleiben?

Es behandelt den **Harness** — Prompts, Guardrails, Memory, Tools, Skills, Scripts, Plugins — als evolvierbares Artefakt. Jeder Task läuft eine budgetierte **Propose → Probe → Compose**-Schleife; erfolgreiche Harnesses und evidenzbasierte Lessons landen in der Domänen-**Library**.

| | |
|---|---|
| Koordinaten | `com.metamorph:metamorph` |
| Repository | https://github.com/linuslin-cto/Metamorph |
| Offline-Demo | **Keine API-Keys nötig** |
| Config-Präfix | `METAMORPH_*` |
| Paper | [Harness² · arXiv:2610.14224](https://arxiv.org/abs/2610.14224) |

<p align="center">
  <a href="#schnellstart"><img src="https://img.shields.io/badge/▶%20Quick%20start-offline%20in%20minutes-111827?style=for-the-badge" alt="Quick start" /></a>
</p>

---

## Inhalt

- [Warum Metamorph?](#warum-metamorph)
- [Highlights](#highlights)
- [Architektur](#architektur)
- [So funktioniert es](#so-funktioniert-es)
- [Voraussetzungen](#voraussetzungen)
- [Schnellstart](#schnellstart)
- [CLI](#cli)
- [Evaluation](#evaluation)
- [Benchmarks](#benchmarks)
- [Konfiguration](#konfiguration)
- [Projektstruktur](#projektstruktur)
- [Internationalisierung](#internationalisierung)
- [Dokumentation](#dokumentation)
- [Mitwirken](#mitwirken)
- [Lizenz](#lizenz)
- [Zitation](#zitation)

---

## Highlights

| Fähigkeit | Was Sie bekommen |
|---|---|
| **Selbst-evolvierende Schleife** | Propose–Probe–Compose mit Ledgers `R=4k` / `P=3k` |
| **Doppelte Rekursion** | `agg` (parallel) · `seq` (sequentiell) |
| **Erfahrungsbibliothek** | Cross-Task-Retention |
| **Offline-first** | Deterministischer Improver + echte Skripte |
| **Scorecard-CLI** | Regenerierbares Markdown / JSON |
| **Surfaces** | OpenCode / Codex |
| **Adapter** | Demo ✅ · LAB / JobBench / WorkBuddy Skelette |
| **i18n-Docs** | EN · zh-CN · ja · ko · es · fr · de |

---

## Architektur

```mermaid
flowchart TB
  subgraph Task["Task-Level-Rekursion"]
    direction LR
    B[Base harness] --> PPC
    subgraph PPC["Propose → Probe → Compose"]
      P1[Propose]
      P2[Probe]
      P3[Compose]
      P1 --> P2 --> P3
    end
    PPC --> SEL[Selection]
  end

  subgraph Harnessing["Harness-Level-Rekursion"]
    LIB[(Domain Library)]
    REF[Reflection]
  end

  SEL --> REF
  REF --> LIB
  LIB -.->|next tasks| B
  SEL --> JUDGE[Judge → Report]
```

```mermaid
flowchart LR
  CLI[cli] --> CORE[core.*]
  CORE --> DEMO[demo]
  CORE --> SUB[substrate]
  CORE --> BENCH[benchmarks.*]
  CORE --> EVAL[eval / judge / report]
  SUB --> OC[OpenCode]
  SUB --> CX[Codex]
  BENCH --> LAB[LAB]
  BENCH --> JB[JobBench]
  BENCH --> WB[WorkBuddy]
```

| Schicht | Package | Rolle |
|---------|---------|-------|
| Rekursion | `core.recursion` | Propose–Probe–Compose |
| Schedule | `core.schedule` | Domain-Sweep, Namespaces, Ledgers |
| Library | `core.library` | Erfahrungserhalt |
| Selection | `core.selection` | Anonymisierte Finals |
| Judge / Report / Eval | `core.judge` · `report` · `eval` | Scoring-Pipeline |
| Tree / Context | `core.tree` · `context` | Harness I/O + Leak-Tripwires |
| Demo | `demo` | Deterministische Offline-Zelle |
| Substrates | `substrate` | OpenCode / Codex |
| Benchmarks | `benchmarks.*` | LAB / JB / WB |

Acht editierbare Oberflächen: **system prompt · guardrails · memory · tool guidance · subagents · skills · scripts · plugins**.

---

## So funktioniert es

1. **Propose** — Harness unter Budget **P** editieren  
2. **Probe** — Kandidaten unter Budget **R** ausführen  
3. **Compose** — annehmen oder ablehnen via `acceptTree`  
4. **Library** — evidenzbasierte Lessons behalten  
5. **Judge / Report** — Selektionen zu mode×k-Figuren bewerten  

**Budgets:** `R = 4k`, `P = 3k` / Modus. **Modi:** `agg` · `seq`.

> Bei `k=1` folgen parallel und sequentiell demselben Verfahren — jede Lücke ist **Rauschboden**. Effekte bei `k≥2` müssen diesen Boden übertreffen.

---

## Voraussetzungen

- **JDK 21+**
- **Maven 3.9+**
- **Python 3** (nur Demo)

---

## Schnellstart

```bash
git clone https://github.com/linuslin-cto/Metamorph.git
cd Metamorph

mvn test

mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="check --bench demo"

mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="demo --output runs/demo --k 2"

mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="eval --output runs/eval --k 1 --report docs/EVAL.md --json docs/eval-scorecard.json"
```

Offline-Vertrag: **[`docs/EVAL.md`](docs/EVAL.md)** → **PASS / 100**.

---

## CLI

Einstiegspunkt: `com.metamorph.cli.MetamorphMain`

```bash
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="<command> [options...]"
```

| Befehl | Beschreibung |
|--------|--------------|
| `demo --output <dir> [--k N]` | Offline Propose–Probe–Compose |
| `eval [--output dir] [--k N]` | Self-Evolution-Scorecard → Markdown/JSON |
| `check [--bench demo\|lab\|jb\|cx\|wb]` | Preflight |
| `judge --ns-dir <path>` | Selektionen bewerten → `judged.json` |
| `report --ns-dir <path>` | mode×k-Zusammenfassungen |
| `bridge ...` | Codex-Bridge-Dateien (startet kein LiteLLM) |
| `setup <jb\|lab\|wb>` | Dry-run-Installationsplan für Upstream-Pins |

---

## Evaluation

| ID | Bedeutung |
|----|-----------|
| `base_fails` | Stock-Harness scheitert (Evolutionsraum) |
| `sweep_complete` | Domain-Sweep sauber beendet |
| `budget_identity` | Ledgers melden `R=4k`, `P=3k` |
| `evolved_passes` | Selektionen bestehen nach Evolution |
| `self_evolution_lift` | Basis-Fail → Evolutions-Pass |
| `library_retention` | Library behält Cross-Task-Material |
| `judge_report` | Judge→Report Mittel ≥ 99% |
| `dual_modes` | `agg` und `seq` bewertet |
| `noise_floor_k1` / `modes_clear_at_k` | k=1-Boden vs k≥2-Clear-Bar |

```bash
mvn -q test -Dtest=SelfEvolutionTest,EvalScorecardTest
```

Snapshot: [`docs/eval-scorecard.json`](docs/eval-scorecard.json)

---

## Benchmarks

| Adapter | Offline | Notizen |
|---------|---------|---------|
| **Demo** | ✅ Voll | Deterministischer Improver; Self-Evolution-Beweis |
| **LAB** | Skelett | Verschachtelte Deliverables; Ausführung braucht Pin |
| **JobBench** | Skelett | Isolation, Staging, Exit-Notes |
| **WorkBuddy** | Skelett | Verifier-Vorrang, Jinja-Check |

Nutzen Sie `setup --dry-run` für den vollständigen Installationsplan.

---

## Konfiguration

Shell-Umgebung überschreibt `.env`. Präfix: **`METAMORPH_`**.

| Variable | Zweck |
|----------|-------|
| `METAMORPH_IMPROVER_MODEL` | Improver-Modell-Id |
| `METAMORPH_SOLVER_MODEL` | Solver-Fallback |
| `METAMORPH_CODEX_BASE_URL` | Codex-Responses-Basis-URL |
| `METAMORPH_CODEX_API_KEY` | Codex-Auth |
| `METAMORPH_CODEX_CONTAINER_URL` | Container-erreichbare Bridge |
| `METAMORPH_RUNS_DIR` | Runs-Wurzel überschreiben |
| `METAMORPH_PROPOSER_CONCURRENCY` | Proposer-Parallelität |

Geheimnisse in `Config.SCRUB_ENV` werden aus Kindprozess-Umgebungen entfernt.

---

## Projektstruktur

```
Metamorph/
├── README.md · README.<locale>.md
├── CONTRIBUTING.md
├── LICENSE
├── docs/
│   ├── i18n.md
│   ├── EVAL.md
│   └── eval-scorecard.json
└── src/main/java/com/metamorph/
    ├── cli/
    ├── core/
    ├── demo/
    ├── benchmarks/
    ├── substrate/
    └── install/
```

---

## Internationalisierung

| Sprache | Datei |
|---------|-------|
| English | [`README.md`](README.md) |
| 简体中文 | [`README.zh-CN.md`](README.zh-CN.md) |
| 日本語 | [`README.ja.md`](README.ja.md) |
| 한국어 | [`README.ko.md`](README.ko.md) |
| Español | [`README.es.md`](README.es.md) |
| Français | [`README.fr.md`](README.fr.md) |
| Deutsch | [`README.de.md`](README.de.md) |

Richtlinie: [`docs/i18n.md`](docs/i18n.md).

---

## Dokumentation

| Doc | Beschreibung |
|-----|--------------|
| [Scorecard](docs/EVAL.md) | Self-Evolution PASS/FAIL |
| [i18n](docs/i18n.md) | Konventionen |
| [Mitwirken](CONTRIBUTING.md) | PR-Checkliste |
| [Eval service](https://github.com/linuslin-cto/metamorph-eval-service) | Optionale Python-Main-Table-API |

---

## Mitwirken

1. Vor dem PR `mvn test` ausführen  
2. Bei CLI-/Eval-Änderungen **alle Locales** aktualisieren  
3. Bei Dimensionsänderungen `docs/EVAL.md` neu erzeugen  

Details: [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## Lizenz

Apache License 2.0 — [`LICENSE`](LICENSE).

---

## Zitation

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
  <b>Metamorph</b> — Harness evolvieren, Modell einfrieren.<br/>
  <sub>Wenn es hilft, ist ein ⭐ der schönste Dank.</sub>
</p>
