<p align="center">
  <img src="https://img.shields.io/badge/Metamorph-Recursive%20Agent%20Harnessing-0f172a?style=for-the-badge" alt="Metamorph" />
</p>

<p align="center">
  <strong>Evoluciona el sistema alrededor del modelo — no los pesos.</strong><br/>
  Implementación Java de <em>Propose → Probe → Compose</em> con presupuesto, para un mundo abierto.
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
  <a href="README.es.md"><b>Español</b></a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

---

## ¿Por qué Metamorph?

La mayoría de stacks de agentes entregan un **prompt fijo + superficie de herramientas**, puntúan una vez y listo.  
El mundo abierto no se detiene: las tareas derivan, los dominios cambian y los jueces rara vez viajan en el contexto.

**Metamorph** formula una pregunta más dura:

> ¿Puede el *entorno de ejecución* mejorarse a sí mismo entre tareas mientras los pesos del modelo permanecen congelados?

Trata el **harness** — prompts, guardrails, memoria, herramientas, skills, scripts, plugins — como un artefacto evolutivo. Cada tarea ejecuta un bucle presupuestado **Propose → Probe → Compose**; los harness exitosos y las lecciones con evidencia entran en la **Library** del dominio.

| | |
|---|---|
| Coordenadas | `com.metamorph:metamorph` |
| Repositorio | https://github.com/linuslin-cto/Metamorph |
| Demo offline | **Sin API keys** |
| Prefijo de config | `METAMORPH_*` |
| Paper | [Harness² · arXiv:2610.14224](https://arxiv.org/abs/2610.14224) |

<p align="center">
  <a href="#inicio-rápido"><img src="https://img.shields.io/badge/▶%20Quick%20start-offline%20in%20minutes-111827?style=for-the-badge" alt="Quick start" /></a>
</p>

---

## Contenidos

- [¿Por qué Metamorph?](#por-qué-metamorph)
- [Destacados](#destacados)
- [Arquitectura](#arquitectura)
- [Cómo funciona](#cómo-funciona)
- [Requisitos](#requisitos)
- [Inicio rápido](#inicio-rápido)
- [CLI](#cli)
- [Evaluación](#evaluación)
- [Benchmarks](#benchmarks)
- [Configuración](#configuración)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Internacionalización](#internacionalización)
- [Documentación](#documentación)
- [Contribuir](#contribuir)
- [Licencia](#licencia)
- [Cita](#cita)

---

## Destacados

| Capacidad | Qué obtienes |
|---|---|
| **Bucle auto-evolutivo** | Propose–Probe–Compose con ledgers `R=4k` / `P=3k` |
| **Doble recursión** | `agg` (paralelo) · `seq` (secuencial) |
| **Biblioteca de experiencia** | Retención entre tareas en un dominio |
| **Offline primero** | Improver determinista + ejecución real de scripts |
| **CLI de scorecard** | Markdown / JSON regenerable |
| **Superficies** | OpenCode / Codex |
| **Adaptadores** | Demo ✅ · LAB / JobBench / WorkBuddy esqueletos |
| **Docs i18n** | EN · zh-CN · ja · ko · es · fr · de |

---

## Arquitectura

```mermaid
flowchart TB
  subgraph Task["Recursión a nivel de tarea"]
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

  subgraph Harnessing["Recursión a nivel de harness"]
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

| Capa | Paquete | Rol |
|------|---------|-----|
| Recursión | `core.recursion` | Propose–Probe–Compose |
| Schedule | `core.schedule` | Barrido de dominio, namespaces, ledgers |
| Library | `core.library` | Retención de experiencia |
| Selection | `core.selection` | Finales anonimizados |
| Judge / Report / Eval | `core.judge` · `report` · `eval` | Pipeline de puntuación |
| Tree / Context | `core.tree` · `context` | Harness I/O + tripwires de fuga |
| Demo | `demo` | Celda offline determinista |
| Substrates | `substrate` | OpenCode / Codex |
| Benchmarks | `benchmarks.*` | LAB / JB / WB |

Ocho superficies editables: **system prompt · guardrails · memory · tool guidance · subagents · skills · scripts · plugins**.

---

## Cómo funciona

1. **Propose** — edita el harness bajo presupuesto **P**  
2. **Probe** — ejecuta candidatos bajo presupuesto **R**  
3. **Compose** — acepta o rechaza vía `acceptTree`  
4. **Library** — conserva lecciones con evidencia  
5. **Judge / Report** — puntúa selecciones en figuras mode×k  

**Presupuestos:** `R = 4k`, `P = 3k` / modo. **Modos:** `agg` · `seq`.

> En `k=1`, paralelo y secuencial siguen el mismo procedimiento — cualquier brecha es **suelo de ruido**. Los efectos en `k≥2` deben superar ese suelo.

---

## Requisitos

- **JDK 21+**
- **Maven 3.9+**
- **Python 3** (solo Demo)

---

## Inicio rápido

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

Contrato offline: **[`docs/EVAL.md`](docs/EVAL.md)** → **PASS / 100**.

---

## CLI

Punto de entrada: `com.metamorph.cli.MetamorphMain`

```bash
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="<command> [options...]"
```

| Comando | Descripción |
|---------|-------------|
| `demo --output <dir> [--k N]` | Propose–Probe–Compose offline |
| `eval [--output dir] [--k N]` | Scorecard de auto-evolución → Markdown/JSON |
| `check [--bench demo\|lab\|jb\|cx\|wb]` | Preflight |
| `judge --ns-dir <path>` | Puntuar selecciones → `judged.json` |
| `report --ns-dir <path>` | Resúmenes mode×k |
| `bridge ...` | Archivos Codex bridge (no inicia LiteLLM) |
| `setup <jb\|lab\|wb>` | Plan dry-run de pins upstream |

---

## Evaluación

| ID | Significado |
|----|-------------|
| `base_fails` | El harness stock falla (hay margen) |
| `sweep_complete` | Barrido de dominio limpio |
| `budget_identity` | Ledgers reportan `R=4k`, `P=3k` |
| `evolved_passes` | Selecciones pasan tras evolucionar |
| `self_evolution_lift` | Fallo base → pase evolucionado |
| `library_retention` | Library retiene material entre tareas |
| `judge_report` | Judge→Report media ≥ 99% |
| `dual_modes` | `agg` y `seq` puntuados |
| `noise_floor_k1` / `modes_clear_at_k` | suelo k=1 vs clear-bar k≥2 |

```bash
mvn -q test -Dtest=SelfEvolutionTest,EvalScorecardTest
```

Snapshot: [`docs/eval-scorecard.json`](docs/eval-scorecard.json)

---

## Benchmarks

| Adaptador | Offline | Notas |
|-----------|---------|-------|
| **Demo** | ✅ Completo | Improver determinista; prueba de auto-evolución |
| **LAB** | Esqueleto | Entregables anidados; ejecutar requiere pin |
| **JobBench** | Esqueleto | Aislamiento, staging, notas de salida |
| **WorkBuddy** | Esqueleto | Precedencia del verificador, Jinja |

Usa `setup --dry-run` para el plan de instalación completo.

---

## Configuración

El entorno de shell sobrescribe `.env`. Prefijo: **`METAMORPH_`**.

| Variable | Propósito |
|----------|-----------|
| `METAMORPH_IMPROVER_MODEL` | Id del improver |
| `METAMORPH_SOLVER_MODEL` | Fallback del solver |
| `METAMORPH_CODEX_BASE_URL` | Base URL de Codex Responses |
| `METAMORPH_CODEX_API_KEY` | Auth Codex |
| `METAMORPH_CODEX_CONTAINER_URL` | Bridge alcanzable desde contenedor |
| `METAMORPH_RUNS_DIR` | Raíz de runs |
| `METAMORPH_PROPOSER_CONCURRENCY` | Concurrencia del proposer |

Los secretos en `Config.SCRUB_ENV` se eliminan del entorno hijo.

---

## Estructura del proyecto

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

## Internacionalización

| Idioma | Archivo |
|--------|---------|
| English | [`README.md`](README.md) |
| 简体中文 | [`README.zh-CN.md`](README.zh-CN.md) |
| 日本語 | [`README.ja.md`](README.ja.md) |
| 한국어 | [`README.ko.md`](README.ko.md) |
| Español | [`README.es.md`](README.es.md) |
| Français | [`README.fr.md`](README.fr.md) |
| Deutsch | [`README.de.md`](README.de.md) |

Política: [`docs/i18n.md`](docs/i18n.md).

---

## Documentación

| Doc | Descripción |
|-----|-------------|
| [Scorecard](docs/EVAL.md) | Auto-evolución PASS/FAIL |
| [i18n](docs/i18n.md) | Convenciones |
| [Contribuir](CONTRIBUTING.md) | Checklist de PR |
| [Eval service](https://github.com/linuslin-cto/metamorph-eval-service) | API Python opcional |

---

## Contribuir

1. Ejecuta `mvn test` antes del PR  
2. Actualiza **todos los locales** si cambian CLI / eval  
3. Regenera `docs/EVAL.md` si cambian dimensiones  

Detalle: [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## Licencia

Apache License 2.0 — [`LICENSE`](LICENSE).

---

## Cita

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
  <b>Metamorph</b> — evoluciona el harness, congela el modelo.<br/>
  <sub>Si te ayuda, una ⭐ es el mejor agradecimiento.</sub>
</p>
