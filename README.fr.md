<p align="center">
  <img src="https://img.shields.io/badge/Metamorph-Recursive%20Agent%20Harnessing-0f172a?style=for-the-badge" alt="Metamorph" />
</p>

<p align="center">
  <strong>Faites évoluer le système autour du modèle — pas les poids.</strong><br/>
  Implémentation Java de <em>Propose → Probe → Compose</em> budgété pour un monde ouvert.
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
  <a href="README.fr.md"><b>Français</b></a> ·
  <a href="README.de.md">Deutsch</a>
</p>

---

## Pourquoi Metamorph ?

La plupart des stacks d’agents livrent un **prompt fixe + surface d’outils**, notent une fois, et s’arrêtent là.  
Le monde ouvert ne reste pas immobile — les tâches dérivent, les domaines changent, et les juges voyagent rarement dans le contexte.

**Metamorph** pose une question plus dure :

> L’*environnement d’exécution* peut-il s’améliorer entre les tâches pendant que les poids du modèle restent figés ?

Il traite le **harness** — prompts, garde-fous, mémoire, outils, skills, scripts, plugins — comme un artefact évolutif. Chaque tâche exécute une boucle budgétée **Propose → Probe → Compose** ; les harness réussis et les leçons étayées rejoignent la **Library** du domaine.

| | |
|---|---|
| Coordonnées | `com.metamorph:metamorph` |
| Dépôt | https://github.com/linuslin-cto/Metamorph |
| Démo offline | **Aucune clé API** |
| Préfixe config | `METAMORPH_*` |
| Article | [Harness² · arXiv:2610.14224](https://arxiv.org/abs/2610.14224) |

<p align="center">
  <a href="#démarrage-rapide"><img src="https://img.shields.io/badge/▶%20Quick%20start-offline%20in%20minutes-111827?style=for-the-badge" alt="Quick start" /></a>
</p>

---

## Sommaire

- [Pourquoi Metamorph ?](#pourquoi-metamorph-)
- [Points forts](#points-forts)
- [Architecture](#architecture)
- [Fonctionnement](#fonctionnement)
- [Prérequis](#prérequis)
- [Démarrage rapide](#démarrage-rapide)
- [CLI](#cli)
- [Évaluation](#évaluation)
- [Benchmarks](#benchmarks)
- [Configuration](#configuration)
- [Structure du projet](#structure-du-projet)
- [Internationalisation](#internationalisation)
- [Documentation](#documentation)
- [Contribuer](#contribuer)
- [Licence](#licence)
- [Citation](#citation)

---

## Points forts

| Capacité | Ce que vous obtenez |
|---|---|
| **Boucle auto-évolutive** | Propose–Probe–Compose avec ledgers `R=4k` / `P=3k` |
| **Double récursion** | `agg` (parallèle) · `seq` (séquentiel) |
| **Bibliothèque d’expérience** | Rétention inter-tâches |
| **Offline d’abord** | Improver déterministe + scripts réels |
| **CLI scorecard** | Markdown / JSON régénérable |
| **Surfaces** | OpenCode / Codex |
| **Adaptateurs** | Demo ✅ · LAB / JobBench / WorkBuddy squelettes |
| **Docs i18n** | EN · zh-CN · ja · ko · es · fr · de |

---

## Architecture

```mermaid
flowchart TB
  subgraph Task["Récursion au niveau tâche"]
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

  subgraph Harnessing["Récursion au niveau harness"]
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

| Couche | Package | Rôle |
|--------|---------|------|
| Récursion | `core.recursion` | Propose–Probe–Compose |
| Schedule | `core.schedule` | Balayage domaine, namespaces, ledgers |
| Library | `core.library` | Rétention d’expérience |
| Selection | `core.selection` | Finales anonymisées |
| Judge / Report / Eval | `core.judge` · `report` · `eval` | Pipeline de notation |
| Tree / Context | `core.tree` · `context` | Harness I/O + tripwires |
| Demo | `demo` | Cellule offline déterministe |
| Substrates | `substrate` | OpenCode / Codex |
| Benchmarks | `benchmarks.*` | LAB / JB / WB |

Huit surfaces éditables : **system prompt · guardrails · memory · tool guidance · subagents · skills · scripts · plugins**.

---

## Fonctionnement

1. **Propose** — édite le harness sous budget **P**  
2. **Probe** — exécute les candidats sous budget **R**  
3. **Compose** — accepte ou refuse via `acceptTree`  
4. **Library** — conserve les leçons étayées  
5. **Judge / Report** — note les sélections en figures mode×k  

**Budgets :** `R = 4k`, `P = 3k` / mode. **Modes :** `agg` · `seq`.

> À `k=1`, parallèle et séquentiel suivent la même procédure — tout écart est un **plancher de bruit**. Les gains à `k≥2` doivent dépasser ce plancher.

---

## Prérequis

- **JDK 21+**
- **Maven 3.9+**
- **Python 3** (Demo uniquement)

---

## Démarrage rapide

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

Contrat offline : **[`docs/EVAL.md`](docs/EVAL.md)** → **PASS / 100**.

---

## CLI

Point d’entrée : `com.metamorph.cli.MetamorphMain`

```bash
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="<command> [options...]"
```

| Commande | Description |
|----------|-------------|
| `demo --output <dir> [--k N]` | Propose–Probe–Compose offline |
| `eval [--output dir] [--k N]` | Scorecard d’auto-évolution → Markdown/JSON |
| `check [--bench demo\|lab\|jb\|cx\|wb]` | Preflight |
| `judge --ns-dir <path>` | Noter les sélections → `judged.json` |
| `report --ns-dir <path>` | Résumés mode×k |
| `bridge ...` | Fichiers Codex bridge (ne démarre pas LiteLLM) |
| `setup <jb\|lab\|wb>` | Plan dry-run des pins upstream |

---

## Évaluation

| ID | Signification |
|----|---------------|
| `base_fails` | Le harness stock échoue (marge d’évolution) |
| `sweep_complete` | Balayage de domaine propre |
| `budget_identity` | Ledgers rapportent `R=4k`, `P=3k` |
| `evolved_passes` | Sélections passent après évolution |
| `self_evolution_lift` | Échec de base → succès évolué |
| `library_retention` | Library conserve le matériel inter-tâches |
| `judge_report` | Judge→Report moyenne ≥ 99% |
| `dual_modes` | `agg` et `seq` notés |
| `noise_floor_k1` / `modes_clear_at_k` | plancher k=1 vs clear-bar k≥2 |

```bash
mvn -q test -Dtest=SelfEvolutionTest,EvalScorecardTest
```

Snapshot : [`docs/eval-scorecard.json`](docs/eval-scorecard.json)

---

## Benchmarks

| Adaptateur | Offline | Notes |
|------------|---------|-------|
| **Demo** | ✅ Complet | Improver déterministe ; preuve d’auto-évolution |
| **LAB** | Squelette | Livrables imbriqués ; exécution nécessite un pin |
| **JobBench** | Squelette | Isolation, staging, notes de sortie |
| **WorkBuddy** | Squelette | Priorité du vérificateur, contrôle Jinja |

Utilisez `setup --dry-run` pour le plan d’installation complet.

---

## Configuration

L’environnement shell écrase `.env`. Préfixe : **`METAMORPH_`**.

| Variable | Objectif |
|----------|---------|
| `METAMORPH_IMPROVER_MODEL` | Id de l’improver |
| `METAMORPH_SOLVER_MODEL` | Fallback du solver |
| `METAMORPH_CODEX_BASE_URL` | Base URL Codex Responses |
| `METAMORPH_CODEX_API_KEY` | Auth Codex |
| `METAMORPH_CODEX_CONTAINER_URL` | Bridge joignable depuis le conteneur |
| `METAMORPH_RUNS_DIR` | Racine des runs |
| `METAMORPH_PROPOSER_CONCURRENCY` | Concurrence du proposer |

Les secrets dans `Config.SCRUB_ENV` sont retirés de l’environnement enfant.

---

## Structure du projet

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

## Internationalisation

| Langue | Fichier |
|--------|---------|
| English | [`README.md`](README.md) |
| 简体中文 | [`README.zh-CN.md`](README.zh-CN.md) |
| 日本語 | [`README.ja.md`](README.ja.md) |
| 한국어 | [`README.ko.md`](README.ko.md) |
| Español | [`README.es.md`](README.es.md) |
| Français | [`README.fr.md`](README.fr.md) |
| Deutsch | [`README.de.md`](README.de.md) |

Politique : [`docs/i18n.md`](docs/i18n.md).

---

## Documentation

| Doc | Description |
|-----|-------------|
| [Scorecard](docs/EVAL.md) | Auto-évolution PASS/FAIL |
| [i18n](docs/i18n.md) | Conventions |
| [Contribuer](CONTRIBUTING.md) | Checklist PR |
| [Eval service](https://github.com/linuslin-cto/metamorph-eval-service) | API Python optionnelle |

---

## Contribuer

1. Lancez `mvn test` avant le PR  
2. Mettez à jour **toutes les locales** si CLI / eval changent  
3. Régénérez `docs/EVAL.md` si les dimensions changent  

Détail : [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## Licence

Apache License 2.0 — [`LICENSE`](LICENSE).

---

## Citation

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
  <b>Metamorph</b> — faites évoluer le harness, figez le modèle.<br/>
  <sub>Si cela vous aide, une ⭐ est le plus beau merci.</sub>
</p>
