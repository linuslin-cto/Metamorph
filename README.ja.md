<p align="center">
  <img src="https://img.shields.io/badge/Metamorph-Recursive%20Agent%20Harnessing-0f172a?style=for-the-badge" alt="Metamorph" />
</p>

<p align="center">
  <strong>重みではなく、モデルを取り巻くシステムを進化させる。</strong><br/>
  オープンワールド向け・予算付き <em>Propose → Probe → Compose</em> 再帰ハーネスの Java 実装。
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
  <a href="README.ja.md"><b>日本語</b></a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

---

## なぜ Metamorph か？

多くのエージェント構成は **固定プロンプト + ツール面** を一度採点して終わりです。  
オープンワールドは止まらない — タスクは流れ、ドメインは変わり、評定器は文脈に乗りません。

**Metamorph** はより難しい問いを立てます：

> モデルの重みを固定したまま、*実行環境*はタスク横断で自己改善できるか？

**ハーネス**（プロンプト、ガードレール、メモリ、ツール、スキル、スクリプト、プラグイン）を進化可能な成果物として扱います。各タスクは予算付き **Propose → Probe → Compose** を実行し、成功したハーネスと根拠付きの学びはドメイン **Library** に蓄積されます。

| | |
|---|---|
| 座標 | `com.metamorph:metamorph` |
| リポジトリ | https://github.com/linuslin-cto/Metamorph |
| オフライン Demo | **API キー不要** |
| 設定プレフィックス | `METAMORPH_*` |
| 論文 | [Harness² · arXiv:2610.14224](https://arxiv.org/abs/2610.14224) |

<p align="center">
  <a href="#クイックスタート"><img src="https://img.shields.io/badge/▶%20Quick%20start-offline%20in%20minutes-111827?style=for-the-badge" alt="Quick start" /></a>
</p>

---

## 目次

- [なぜ Metamorph か？](#なぜ-metamorph-か)
- [ハイライト](#ハイライト)
- [アーキテクチャ](#アーキテクチャ)
- [仕組み](#仕組み)
- [要件](#要件)
- [クイックスタート](#クイックスタート)
- [CLI](#cli)
- [評価](#評価)
- [ベンチマーク](#ベンチマーク)
- [設定](#設定)
- [プロジェクト構成](#プロジェクト構成)
- [国際化](#国際化)
- [ドキュメント](#ドキュメント)
- [コントリビューション](#コントリビューション)
- [ライセンス](#ライセンス)
- [引用](#引用)

---

## ハイライト

| 機能 | 内容 |
|---|---|
| **自己進化ループ** | `R=4k` / `P=3k` 台帳付き Propose–Probe–Compose |
| **二重再帰** | `agg`（並列探索）· `seq`（逐次洗練） |
| **経験ライブラリ** | ドメイン内の横断保持 |
| **オフライン優先** | 決定論的 improver + 実スクリプト実行 |
| **スコアカード CLI** | Markdown / JSON 再生成（`metamorph eval`） |
| **実行サーフェス** | OpenCode / Codex ツリー仕様と軌跡レンダラ |
| **ベンチアダプタ** | Demo ✅ · LAB / JobBench / WorkBuddy スケルトン |
| **多言語ドキュメント** | EN · zh-CN · ja · ko · es · fr · de |

---

## アーキテクチャ

```mermaid
flowchart TB
  subgraph Task["タスクレベル再帰"]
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

  subgraph Harnessing["ハーネスレベル再帰"]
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

| 層 | パッケージ | 役割 |
|----|-----------|------|
| 再帰 | `core.recursion` | Propose–Probe–Compose |
| スケジュール | `core.schedule` | ドメイン掃引、名前空間、台帳 |
| ライブラリ | `core.library` | 経験保持 |
| 選択 | `core.selection` | 匿名化された最終選択 |
| Judge / Report / Eval | `core.judge` · `report` · `eval` | 採点パイプライン |
| Tree / Context | `core.tree` · `context` | Harness I/O + 漏洩 tripwire |
| Demo | `demo` | 決定論的オフラインセル |
| Substrates | `substrate` | OpenCode / Codex |
| Benchmarks | `benchmarks.*` | LAB / JB / WB |

8 つの編集可能面: **system prompt · guardrails · memory · tool guidance · subagents · skills · scripts · plugins**。

---

## 仕組み

1. **Propose** — 改善予算 **P** でハーネスを編集  
2. **Probe** — ロールアウト予算 **R** で候補を実行  
3. **Compose** — `acceptTree` で採否  
4. **Library** — 根拠付き学びを保持  
5. **Judge / Report** — mode×k 図へ採点  

**予算:** `R = 4k` rollouts、`P = 3k` 改善段階 / モード。  
**モード:** `agg`（並列）· `seq`（逐次）。

> `k=1` では並列と逐次は同じ手順 — 差は **ノイズフロア**。`k≥2` の効果はそのフロアを超えなければならない。

対照的洗練は、同一タスク上の異なるハーネスの*振る舞い*を比較します — 改善中に評定器・ルーブリック・正解を覗きません。

---

## 要件

- **JDK 21+**
- **Maven 3.9+**
- **Python 3**（Demo スクリプト実行のみ）

---

## クイックスタート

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

最新オフライン契約: **[`docs/EVAL.md`](docs/EVAL.md)** → **PASS / 100**。

---

## CLI

エントリポイント: `com.metamorph.cli.MetamorphMain`

```bash
mvn -q exec:java -Dexec.mainClass=com.metamorph.cli.MetamorphMain \
  -Dexec.args="<command> [options...]"
```

| コマンド | 説明 |
|---------|------|
| `demo --output <dir> [--k N]` | オフライン Propose–Probe–Compose |
| `eval [--output dir] [--k N]` | 自己進化スコアカード → Markdown/JSON |
| `check [--bench demo\|lab\|jb\|cx\|wb]` | ベンチ / Codex プリフライト |
| `judge --ns-dir <path>` | 選択を採点 → `judged.json` |
| `report --ns-dir <path>` | mode×k 要約を表示 |
| `bridge ...` | Codex bridge ファイル作成（LiteLLM は起動しない） |
| `setup <jb\|lab\|wb>` | 上流 pin の dry-run 導入計画 |

---

## 評価

| ID | 意味 |
|----|------|
| `base_fails` | 在庫ハーネスが失敗（進化の余地） |
| `sweep_complete` | ドメイン掃引が完了 |
| `budget_identity` | 台帳が `R=4k`, `P=3k` を報告 |
| `evolved_passes` | 進化後の選択が合格 |
| `self_evolution_lift` | 基線失敗 → 進化合格 |
| `library_retention` | Library が横断材料を保持 |
| `judge_report` | Judge→Report 平均 ≥ 99% |
| `dual_modes` | `agg` と `seq` の両方を採点 |
| `noise_floor_k1` / `modes_clear_at_k` | k=1 フロア vs k≥2 クリア |

```bash
mvn -q test -Dtest=SelfEvolutionTest,EvalScorecardTest
```

機械可読スナップショット: [`docs/eval-scorecard.json`](docs/eval-scorecard.json)

---

## ベンチマーク

| アダプタ | オフライン | メモ |
|---------|------------|------|
| **Demo** | ✅ 完全 | 決定論的 improver；自己進化の証明 |
| **LAB** | スケルトン | ネスト成果物；実行には上流 pin が必要 |
| **JobBench** | スケルトン | 隔離、ステージング、終了ノート、ルーブリック隔離 |
| **WorkBuddy** | スケルトン | 検証スコア優先、Jinja チェック |

ライブ実行器は既定のオフライン経路外。`setup --dry-run` で完全導入計画を確認。

---

## 設定

Shell 環境が `.env` を上書き。プレフィックス: **`METAMORPH_`**。

| 変数 | 用途 |
|------|------|
| `METAMORPH_IMPROVER_MODEL` | Improver モデル id |
| `METAMORPH_SOLVER_MODEL` | Solver フォールバック |
| `METAMORPH_CODEX_BASE_URL` | Codex Responses ベース URL |
| `METAMORPH_CODEX_API_KEY` | Codex 認証 |
| `METAMORPH_CODEX_CONTAINER_URL` | コンテナ到達可能な bridge |
| `METAMORPH_RUNS_DIR` | runs ルート上書き |
| `METAMORPH_PROPOSER_CONCURRENCY` | Proposer 並行度 |

`Config.SCRUB_ENV` の秘密情報は子プロセス環境から除去されます。

---

## プロジェクト構成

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

## 国際化

| 言語 | ファイル |
|------|----------|
| English | [`README.md`](README.md) |
| 简体中文 | [`README.zh-CN.md`](README.zh-CN.md) |
| 日本語 | [`README.ja.md`](README.ja.md) |
| 한국어 | [`README.ko.md`](README.ko.md) |
| Español | [`README.es.md`](README.es.md) |
| Français | [`README.fr.md`](README.fr.md) |
| Deutsch | [`README.de.md`](README.de.md) |

方針: [`docs/i18n.md`](docs/i18n.md)。識別子・CLI・環境変数は常に英語。

---

## ドキュメント

| ドキュメント | 説明 |
|-------------|------|
| [評価スコアカード](docs/EVAL.md) | 自己進化 PASS/FAIL |
| [i18n ガイド](docs/i18n.md) | 言語規約 |
| [コントリビューション](CONTRIBUTING.md) | PR チェックリスト |
| [Eval service](https://github.com/linuslin-cto/metamorph-eval-service) | 任意の Python メインテーブル API |

---

## コントリビューション

1. PR 前に `mvn test`  
2. ユーザー向け CLI / 評価セマンティクス変更時は **全ロケール** を更新  
3. スコアカード次元変更時は `docs/EVAL.md` を再生成  

詳細: [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## ライセンス

Apache License 2.0 — [`LICENSE`](LICENSE)。  
第三者ベンチマークと pin は上流ライセンスを保持します。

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
  <b>Metamorph</b> — ハーネスを進化させ、モデルは固定。<br/>
  <sub>役に立ったら ⭐ をお願いします。</sub>
</p>
