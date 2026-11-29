<p align="center">
  <img src="https://img.shields.io/badge/Metamorph-Recursive%20Agent%20Harnessing-0f172a?style=for-the-badge" alt="Metamorph" />
</p>

<p align="center">
  <strong>가중치가 아니라, 모델 주변 시스템을 진화시킨다.</strong><br/>
  오픈월드용 예산형 <em>Propose → Probe → Compose</em> 재귀 하네스의 Java 구현.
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
  <a href="README.ko.md"><b>한국어</b></a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

---

## 왜 Metamorph인가?

대부분 에이전트 스택은 **고정 프롬프트 + 도구 표면**을 한 번 채점하고 끝입니다.  
오픈월드는 멈추지 않습니다 — 작업이 흐르고, 도메인이 바뀌며, 채점기는 문맥에 동승하지 않습니다.

**Metamorph**는 더 어려운 질문을 던집니다:

> 모델 가중치를 고정한 채, *실행 환경*이 작업 간에 스스로 개선될 수 있는가?

**하네스**(프롬프트, 가드레일, 메모리, 도구, 스킬, 스크립트, 플러그인)를 진화 가능한 산출물로 취급합니다. 각 작업은 예산형 **Propose → Probe → Compose**를 돌리고, 성공한 하네스와 근거 있는 교훈은 도메인 **Library**에 쌓입니다.

| | |
|---|---|
| 좌표 | `com.metamorph:metamorph` |
| 저장소 | https://github.com/linuslin-cto/Metamorph |
| 오프라인 Demo | **API 키 불필요** |
| 설정 접두사 | `METAMORPH_*` |
| 논문 | [Harness² · arXiv:2610.14224](https://arxiv.org/abs/2610.14224) |

<p align="center">
  <a href="#빠른-시작"><img src="https://img.shields.io/badge/▶%20Quick%20start-offline%20in%20minutes-111827?style=for-the-badge" alt="Quick start" /></a>
</p>

---

## 목차

- [왜 Metamorph인가?](#왜-metamorph인가)
- [하이라이트](#하이라이트)
- [아키텍처](#아키텍처)
- [동작 방식](#동작-방식)
- [요구 사항](#요구-사항)
- [빠른 시작](#빠른-시작)
- [CLI](#cli)
- [평가](#평가)
- [벤치마크](#벤치마크)
- [설정](#설정)
- [프로젝트 구조](#프로젝트-구조)
- [국제화](#국제화)
- [문서](#문서)
- [기여](#기여)
- [라이선스](#라이선스)
- [인용](#인용)

---

## 하이라이트

| 기능 | 내용 |
|---|---|
| **자기 진화 루프** | `R=4k` / `P=3k` 원장과 Propose–Probe–Compose |
| **이중 재귀** | `agg`(병렬) · `seq`(순차) |
| **경험 라이브러리** | 도메인 내 교차 작업 보존 |
| **오프라인 우선** | 결정적 improver + 실제 스크립트 실행 |
| **스코어카드 CLI** | Markdown / JSON 재생성 |
| **실행 표면** | OpenCode / Codex |
| **벤치 어댑터** | Demo ✅ · LAB / JobBench / WorkBuddy 스켈레톤 |
| **다국어 문서** | EN · zh-CN · ja · ko · es · fr · de |

---

## 아키텍처

```mermaid
flowchart TB
  subgraph Task["작업 수준 재귀"]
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

  subgraph Harnessing["하네스 수준 재귀"]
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

| 계층 | 패키지 | 역할 |
|------|--------|------|
| 재귀 | `core.recursion` | Propose–Probe–Compose |
| 스케줄 | `core.schedule` | 도메인 스윕, 네임스페이스, 원장 |
| 라이브러리 | `core.library` | 경험 보존 |
| 선택 | `core.selection` | 익명화된 최종 선택 |
| Judge / Report / Eval | `core.judge` · `report` · `eval` | 채점 파이프라인 |
| Tree / Context | `core.tree` · `context` | Harness I/O + 누출 tripwire |
| Demo | `demo` | 결정적 오프라인 셀 |
| Substrates | `substrate` | OpenCode / Codex |
| Benchmarks | `benchmarks.*` | LAB / JB / WB |

8개 편집 가능 표면: **system prompt · guardrails · memory · tool guidance · subagents · skills · scripts · plugins**.

---

## 동작 방식

1. **Propose** — 개선 예산 **P**로 하네스 편집  
2. **Probe** — 롤아웃 예산 **R**로 후보 실행  
3. **Compose** — `acceptTree`로 수락/거부  
4. **Library** — 근거 있는 교훈 보존  
5. **Judge / Report** — mode×k 채점  

**예산:** `R = 4k`, `P = 3k` / 모드. **모드:** `agg` · `seq`.

> `k=1`에서 병렬과 순차는 동일 절차 — 차이는 **노이즈 플로어**. `k≥2` 효과는 그 플로어를 넘어야 합니다.

대조적 정제는 동일 작업에서 서로 다른 하네스의 *행동*을 비교합니다 — 개선 중 채점기·루브릭·정답을 엿보지 않습니다.

---

## 요구 사항

- **JDK 21+**
- **Maven 3.9+**
- **Python 3** (Demo만)

---

## 빠른 시작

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

최신 오프라인 계약: **[`docs/EVAL.md`](docs/EVAL.md)** → **PASS / 100**.

---

## CLI

진입점: `com.metamorph.cli.MetamorphMain`

```bash
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="<command> [options...]"
```

| 명령 | 설명 |
|------|------|
| `demo --output <dir> [--k N]` | 오프라인 Propose–Probe–Compose |
| `eval [--output dir] [--k N]` | 자기 진화 스코어카드 → Markdown/JSON |
| `check [--bench demo\|lab\|jb\|cx\|wb]` | 벤치 / Codex 프리플라이트 |
| `judge --ns-dir <path>` | 선택 채점 → `judged.json` |
| `report --ns-dir <path>` | mode×k 요약 출력 |
| `bridge ...` | Codex bridge 파일 작성 (LiteLLM 미기동) |
| `setup <jb\|lab\|wb>` | 업스트림 pin dry-run 설치 계획 |

---

## 평가

| ID | 의미 |
|----|------|
| `base_fails` | 재고 하네스 실패 (진화 여지) |
| `sweep_complete` | 도메인 스윕 완료 |
| `budget_identity` | 원장이 `R=4k`, `P=3k` 보고 |
| `evolved_passes` | 진화 후 선택 통과 |
| `self_evolution_lift` | 기준 실패 → 진화 통과 |
| `library_retention` | Library가 교차 재료 유지 |
| `judge_report` | Judge→Report 평균 ≥ 99% |
| `dual_modes` | `agg`와 `seq` 모두 채점 |
| `noise_floor_k1` / `modes_clear_at_k` | k=1 플로어 vs k≥2 클리어 |

```bash
mvn -q test -Dtest=SelfEvolutionTest,EvalScorecardTest
```

기계 판독 스냅샷: [`docs/eval-scorecard.json`](docs/eval-scorecard.json)

---

## 벤치마크

| 어댑터 | 오프라인 | 메모 |
|--------|----------|------|
| **Demo** | ✅ 완전 | 결정적 improver; 자기 진화 증명 |
| **LAB** | 스켈레톤 | 중첩 산출물; 실행에 업스트림 pin 필요 |
| **JobBench** | 스켈레톤 | 격리, 스테이징, 종료 노트, 루브릭 격리 |
| **WorkBuddy** | 스켈레톤 | 검증 점수 우선, Jinja 검사 |

라이브 실행기는 기본 오프라인 경로 밖. `setup --dry-run`으로 전체 설치 계획 확인.

---

## 설정

셸 환경이 `.env`를 덮어씀. 접두사: **`METAMORPH_`**.

| 변수 | 용도 |
|------|------|
| `METAMORPH_IMPROVER_MODEL` | Improver 모델 id |
| `METAMORPH_SOLVER_MODEL` | Solver 폴백 |
| `METAMORPH_CODEX_BASE_URL` | Codex Responses 베이스 URL |
| `METAMORPH_CODEX_API_KEY` | Codex 인증 |
| `METAMORPH_CODEX_CONTAINER_URL` | 컨테이너 도달 가능 bridge |
| `METAMORPH_RUNS_DIR` | runs 루트 덮어쓰기 |
| `METAMORPH_PROPOSER_CONCURRENCY` | Proposer 동시성 |

`Config.SCRUB_ENV`의 비밀은 자식 프로세스 환경에서 제거됩니다.

---

## 프로젝트 구조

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

## 국제화

| 언어 | 파일 |
|------|------|
| English | [`README.md`](README.md) |
| 简体中文 | [`README.zh-CN.md`](README.zh-CN.md) |
| 日本語 | [`README.ja.md`](README.ja.md) |
| 한국어 | [`README.ko.md`](README.ko.md) |
| Español | [`README.es.md`](README.es.md) |
| Français | [`README.fr.md`](README.fr.md) |
| Deutsch | [`README.de.md`](README.de.md) |

정책: [`docs/i18n.md`](docs/i18n.md). 식별자·CLI·환경 변수는 항상 영어.

---

## 문서

| 문서 | 설명 |
|------|------|
| [평가 스코어카드](docs/EVAL.md) | 자기 진화 PASS/FAIL |
| [i18n 가이드](docs/i18n.md) | 언어 규칙 |
| [기여](CONTRIBUTING.md) | PR 체크리스트 |
| [Eval service](https://github.com/linuslin-cto/metamorph-eval-service) | 선택적 Python 메인 테이블 API |

---

## 기여

1. PR 전 `mvn test`  
2. 사용자 대면 CLI / 평가 의미 변경 시 **모든 로케일** 업데이트  
3. 스코어카드 차원 변경 시 `docs/EVAL.md` 재생성  

전체: [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## 라이선스

Apache License 2.0 — [`LICENSE`](LICENSE).  
서드파티 벤치마크와 pin은 업스트림 라이선스를 유지합니다.

---

## 인용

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
  <b>Metamorph</b> — 하네스는 진화, 모델은 고정.<br/>
  <sub>도움이 되었다면 ⭐ 부탁드립니다.</sub>
</p>
