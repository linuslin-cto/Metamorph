<p align="center">
  <img src="https://img.shields.io/badge/Metamorph-递归智能体装配-0f172a?style=for-the-badge" alt="Metamorph" />
</p>

<p align="center">
  <strong>进化模型周围的系统，而不是权重。</strong><br/>
  预算化 <em>Propose → Probe → Compose</em> 递归装配的 Java 实现，面向开放世界任务。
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
  <a href="README.zh-CN.md"><b>简体中文</b></a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

---

## 为什么是 Metamorph？

多数 Agent 栈交付的是**固定提示词 + 工具面**，跑一轮分数就结束。  
开放世界不会停：任务漂移、域切换，判分器也很少跟进上下文。

**Metamorph** 问的是更难的问题：

> 在模型权重冻结时，*执行环境*能否跨任务自我改进？

它把 **harness**（提示、护栏、记忆、工具、技能、脚本、插件）当作可进化产物。每个任务跑一轮预算化的 **Propose → Probe → Compose**；成功的装配与有证据的经验进入域级 **Library**，服务下一题。

| | |
|---|---|
| 坐标 | `com.metamorph:metamorph` |
| 仓库 | https://github.com/linuslin-cto/Metamorph |
| 离线 Demo | **无需 API Key** |
| 配置前缀 | `METAMORPH_*` |
| 方法论文 | [Harness² · arXiv:2610.14224](https://arxiv.org/abs/2610.14224) |

<p align="center">
  <a href="#快速开始"><img src="https://img.shields.io/badge/▶%20快速开始-几分钟离线跑通-111827?style=for-the-badge" alt="快速开始" /></a>
</p>

---

## 目录

- [为什么是 Metamorph？](#为什么是-metamorph)
- [亮点](#亮点)
- [架构](#架构)
- [工作原理](#工作原理)
- [环境要求](#环境要求)
- [快速开始](#快速开始)
- [CLI](#cli)
- [评测](#评测)
- [基准适配器](#基准适配器)
- [配置](#配置)
- [项目结构](#项目结构)
- [国际化](#国际化)
- [文档](#文档)
- [贡献](#贡献)
- [许可证](#许可证)
- [引用](#引用)

---

## 亮点

| 能力 | 你得到什么 |
|---|---|
| **自进化闭环** | Propose–Probe–Compose，显式 `R=4k` / `P=3k` 账本 |
| **双递归模式** | `agg`（并行探索）· `seq`（串行精炼） |
| **经验库** | 域内跨任务保留 |
| **离线优先** | 确定性 improver + 真实脚本执行，零云依赖 |
| **记分卡 CLI** | 可重生成 Markdown / JSON（`metamorph eval`） |
| **执行表面** | OpenCode / Codex 树规格与轨迹渲染 |
| **基准适配器** | Demo ✅ · LAB / JobBench / WorkBuddy 骨架 |
| **多语言文档** | EN · zh-CN · ja · ko · es · fr · de |

---

## 架构

两层递归，模型冻结：

```mermaid
flowchart TB
  subgraph Task["任务级递归"]
    direction LR
    B[基础 harness] --> PPC
    subgraph PPC["Propose → Probe → Compose"]
      P1[提出编辑]
      P2[探测 rollout]
      P3[合成精炼 harness]
      P1 --> P2 --> P3
    end
    PPC --> SEL[选择]
  end

  subgraph Harnessing["装配级递归"]
    LIB[(域级 Library)]
    REF[反思 / 经验]
  end

  SEL --> REF
  REF --> LIB
  LIB -.->|后续任务| B
  SEL --> JUDGE[Judge → Report]
```

**包图**（方法 / 执行器 / 基准分离 —— 分数永不泄漏进 improver 上下文）：

```mermaid
flowchart LR
  CLI[cli] --> CORE[core.*]
  CORE --> DEMO[demo]
  CORE --> SUB[substrate]
  CORE --> BENCH[benchmarks.*]
  CORE --> EVAL[eval / judge / report]
  SUB --> OC[OpenCode 表面]
  SUB --> CX[Codex 表面]
  BENCH --> LAB[LAB]
  BENCH --> JB[JobBench]
  BENCH --> WB[WorkBuddy]
```

| 层 | 包 | 职责 |
|----|-----|------|
| 递归 | `core.recursion` | Propose–Probe–Compose 阶段 |
| 调度 | `core.schedule` | 域扫、命名空间、账本 |
| 库 | `core.library` | 经验保留 |
| 选择 | `core.selection` | 匿名终态选择 |
| 判分 / 报告 / 评测 | `core.judge` · `report` · `eval` | 打分流水线 |
| 树 / 上下文 | `core.tree` · `context` | Harness I/O + 泄漏 tripwire |
| Demo | `demo` | 确定性离线单元 |
| 表面 | `substrate` | OpenCode / Codex |
| 基准 | `benchmarks.*` | LAB / JB / WB 适配器 |

八个可编辑表面：**system prompt · guardrails · memory · tool guidance · subagents · skills · scripts · plugins**。

---

## 工作原理

1. **Propose** — 在改进预算 **P** 下编辑 harness  
2. **Probe** — 在 rollout 预算 **R** 下执行候选  
3. **Compose** — 经 `acceptTree` 接受或拒绝  
4. **Library** — 保留有证据的经验供后续任务  
5. **Judge / Report** — 将选择打成 mode×k 图表  

**预算（论文恒等式）：** `R = 4k` rollouts，`P = 3k` 改进阶段 / 模式。  
**模式：** `agg`（并行）· `seq`（串行）。

> `k=1` 时并行与串行过程相同 —— 分差是**噪声地板**，不是效应。`k≥2` 的增益必须越过该地板。

对比精炼比较同一任务上不同 harness 的*行为* —— 改进阶段不偷看判分器、量表或标准答案。

---

## 环境要求

- **JDK 21+**
- **Maven 3.9+**
- **Python 3**（仅 Demo 脚本执行器）

---

## 快速开始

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

最新离线契约：**[`docs/EVAL.md`](docs/EVAL.md)** → **PASS / 100**。

---

## CLI

入口：`com.metamorph.cli.MetamorphMain`

```bash
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="<command> [options...]"
```

| 命令 | 说明 |
|------|------|
| `demo --output <dir> [--k N]` | 离线 Propose–Probe–Compose |
| `eval [--output dir] [--k N]` | 自进化记分卡 → Markdown/JSON |
| `check [--bench demo\|lab\|jb\|cx\|wb]` | 基准 / Codex 表面预检 |
| `judge --ns-dir <path>` | 对选择打分 → `judged.json` |
| `report --ns-dir <path>` | 打印 mode×k 摘要 |
| `bridge ...` | 写 Codex bridge 文件（不启动 LiteLLM） |
| `setup <jb\|lab\|wb>` | 上游 pin 安装计划 dry-run |

---

## 评测

| ID | 含义 |
|----|------|
| `base_fails` | 库存 harness 失败（有进化空间） |
| `sweep_complete` | 域扫干净完成 |
| `budget_identity` | 账本报告 `R=4k`, `P=3k` |
| `evolved_passes` | 进化后选择通过 |
| `self_evolution_lift` | 基线失败 → 进化通过 |
| `library_retention` | Library 保留跨任务材料 |
| `judge_report` | Judge→Report 均值 ≥ 99% |
| `dual_modes` | `agg` 与 `seq` 均已打分 |
| `noise_floor_k1` / `modes_clear_at_k` | k=1 地板 vs k≥2 清障 |

```bash
mvn -q test -Dtest=SelfEvolutionTest,EvalScorecardTest
```

机器可读快照：[`docs/eval-scorecard.json`](docs/eval-scorecard.json)

---

## 基准适配器

| 适配器 | 离线状态 | 说明 |
|--------|----------|------|
| **Demo** | ✅ 完整 | 确定性 improver；自进化证明 |
| **LAB** | 骨架 | 嵌套交付物；执行需上游 pin |
| **JobBench** | 骨架 | 隔离、暂存、退出说明、量表隔离 |
| **WorkBuddy** | 骨架 | 校验分优先、Jinja 检查 |

默认离线路径不含 live 执行器。用 `setup --dry-run` 查看完整安装计划。

---

## 配置

Shell 环境覆盖 `.env`。前缀：**`METAMORPH_`**。

| 变量 | 用途 |
|------|------|
| `METAMORPH_IMPROVER_MODEL` | Improver 模型 id |
| `METAMORPH_SOLVER_MODEL` | Solver 回退 |
| `METAMORPH_CODEX_BASE_URL` | Codex Responses 基址 |
| `METAMORPH_CODEX_API_KEY` | Codex 鉴权 |
| `METAMORPH_CODEX_CONTAINER_URL` | 容器可达 bridge |
| `METAMORPH_RUNS_DIR` | 覆盖 runs 根目录 |
| `METAMORPH_PROPOSER_CONCURRENCY` | Proposer 并发 |

`Config.SCRUB_ENV` 中的密钥会从子进程环境剥离。

---

## 项目结构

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

## 国际化

| 语言 | 文件 |
|------|------|
| English（默认） | [`README.md`](README.md) |
| 简体中文 | [`README.zh-CN.md`](README.zh-CN.md) |
| 日本語 | [`README.ja.md`](README.ja.md) |
| 한국어 | [`README.ko.md`](README.ko.md) |
| Español | [`README.es.md`](README.es.md) |
| Français | [`README.fr.md`](README.fr.md) |
| Deutsch | [`README.de.md`](README.de.md) |

约定见 [`docs/i18n.md`](docs/i18n.md)。标识符、CLI 标志与环境变量在所有语言中保持英文。

---

## 文档

| 文档 | 说明 |
|------|------|
| [评测记分卡](docs/EVAL.md) | 自进化 PASS/FAIL |
| [国际化指南](docs/i18n.md) | 语言约定 |
| [贡献指南](CONTRIBUTING.md) | PR 清单 |
| [评测服务](https://github.com/linuslin-cto/metamorph-eval-service) | 可选 Python 主表 API |

---

## 贡献

1. 开 PR 前运行 `mvn test`  
2. 变更面向用户的 CLI / 评测语义时，更新**全部已发布 README 语言**  
3. 记分卡维度变更时重生成 `docs/EVAL.md`  

完整清单：[`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## 许可证

Apache License 2.0 — 见 [`LICENSE`](LICENSE)。  
第三方基准与 pin 保留各自上游许可证。

---

## 引用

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
  <b>Metamorph</b> — 进化 harness，冻结模型。<br/>
  <sub>若对研究或产品有帮助，一颗 ⭐ 就是最好的回馈。</sub>
</p>
