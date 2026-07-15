# rag-accuracy-research

RAG（Retrieval-Augmented Generation）の**精度向上**に関する技術・論文・実装をまとめるリサーチリポジトリ。

「リランキング」のような検索側の話ではなく、その手前にある
**ドキュメントをどう変換し、どう構造化して貯めるか（Storage / Indexing 設計）**に焦点を当てる。

## 役割分担

| 担当 | やること |
|---|---|
| **Claude** | ① **検索ワード・技術名を出す** → [`docs/keywords.md`](docs/keywords.md)<br>② **投げられた記事をわかりやすくまとめる** → `notes/` → `tech/` → `synthesis/matrix.md` |
| **リポジトリ所有者** | **掘る**（何を読むか決めて記事を投げる）・**判断する**（何を採用するか決める） |

Claude は採否の判断をしない。詳細は [`docs/00-scope.md`](docs/00-scope.md)。

---

## 達成条件

集める手法は、以下 3 つを満たす構成に寄与するものに限る。

1. リテラシーの低い顧客でも使える（検索側は ChatGPT 的に何でもこなせる）
2. **登録側は「情報の分け方」を一切考えずにただ貯められること** ← 最重要制約
3. **RAG の精度が担保されること**

条件 2 より、**人手でのタグ付け・フォルダ分け・階層指定を要求する手法は集めない**。

どんな構造（フラット / 階層ツリー / グラフ / 要約ツリー）も、この 3 条件に対する手段の候補として
同列に扱う。**特定の構造を前提に置かない。**

## 前提

- **Parse / Chunk は自前でやらない**（コスパが悪い）。**GCP Document AI Layout Parser** に任せ、
  その出力（テキスト + 文書内の階層）を入力として受け取る。よって「よりよい分割・パース手法」は集めない
- **検索側は Google ADK（Agent Development Kit）で組んだ Agentic RAG。**
  検索は 1 回のベクトル検索ではなく、エージェントがツールを複数回・自律的に呼ぶループになる。
  そのため手法は「索引側に構造を持たせるのか、エージェントの探索ループで代替できるのか」
  「エージェントにどんなツールとして露出できるか」という観点でも整理する

## スコープ

| ジャンル | 扱い |
|---|---|
| A1 Parsing（PDF → 構造化） | 対象外（GCP Layout Parser の進化に賭ける） |
| A2 Chunking（分割設計） | 対象外（同上） |
| **A3 Indexing / Storage 設計** | **★対象** — 階層ツリー / 親子 / graph、複数文書の組織化、更新・削除 |
| **A4 Metadata 設計・付与** | **★対象** — どのフィールドが効くか。自動付与できるか |
| **A5 Embedding / 自動エンリッチ** | **★対象** — Contextual Retrieval, Late Chunking 等 |
| B 系（Query 変換 / Retrieval / Reranking / Generation） | 対象外 |
| C 系（Evaluation / Agentic） | 対象外 |

## 数値の扱い

**数値はすべて文献・公式ドキュメント由来のものに限る。自作のベンチマークは行わない。**
効果量は必ず「どのベンチマークで、何と比較して」を併記する。数値がないものは
「定量評価なし」と明記する（空欄と未調査を区別する）。

---

## ディレクトリ構成

```
docs/
  00-scope.md              役割分担・達成条件・前提・スコープ・ソースのティア
  glossary.md              ★用語集（RAPTOR とは何か等。ざっくり版）
  keywords.md              ★検索ワード・技術名の見取り図（掘る入口）
  search-log.md            読んだ / 見送った記録・将来調査

notes/<手法>/<ソース>.md   ★1ソース1ファイル。手法ごとにディレクトリを切る
  llm-wiki/
    karpathy-llm-wiki.md
    okf-open-knowledge-format.md
  agent-skills/
    adk-skills.md

tech/<手法>.md             ★手法単位の集約ノート
  llm-wiki.md                複数ソースの証拠を1手法にまとめ、列方向に読める形にする
  agent-skills.md

synthesis/
  matrix.md                手法 × 論点の比較表（判断ではなく一覧）
  benchmark-cost.md        ★「ベンチマークが欲しい」と言われたときに何が必要か（出典つき・図あり）

templates/
  source-note.md           ソースノートのひな型
  tech-note.md             技術ノートのひな型

assets/                    図・スクリーンショット
```

- **手法ごとにディレクトリを切る。** `notes/<手法>/` にソース、`tech/<手法>.md` に集約
- **1 ソースが複数手法にまたがる場合は、主たる手法のディレクトリに 1 つだけ置く。**
  他の手法からは**リンクで参照**する（複製しない）
- **論文と技術記事を分けない** — 公式ブログと査読論文が同じ論点で対決する場面が頻発するため。
  種別は frontmatter の `type` で表現する
- **`tech/` が集約層** — 「何が言えて、何が言えていないか」は手法単位でしか見えないため

---

## 流れ

1. Claude が [`docs/keywords.md`](docs/keywords.md) に技術名・検索ワードを出す
2. 所有者がそれを入口に掘り、読むと決めた記事を投げる
3. Claude が `notes/` に 1 ソース 1 ファイルでまとめる
4. 同じ技術を扱う記事が溜まったら `tech/` に集約し、`synthesis/matrix.md` で横並びにする
5. 採否は所有者が決める

---

## ソース索引

| 手法 | ソース | type | tier | 達成条件 | status |
|---|---|---|---|---|---|
| [llm-wiki](tech/llm-wiki.md) | [LLM Wiki（Karpathy, gist）](notes/llm-wiki/karpathy-llm-wiki.md) | blog | B | 1,2,3 | done |
| [llm-wiki](tech/llm-wiki.md) | [Open Knowledge Format（Google Cloud）](notes/llm-wiki/okf-open-knowledge-format.md) | doc | B+ | 1,2,3 | done |
| [agent-skills](tech/agent-skills.md) | [ADK Agents with Skills（Google）](notes/agent-skills/adk-skills.md) | blog | B+ | 1 | done |
| [provenance-trace](tech/provenance-trace.md) | [自己改善型の税務エージェント（OpenAI × Thrive）](notes/provenance-trace/openai-thrive-tax-agent.md) | blog | B | 2,3 | done |
| [rag-evaluation](tech/rag-evaluation.md) | [Don't Use LLMs to Make Relevance Judgments（Soboroff, NIST）](notes/rag-evaluation/soboroff-dont-use-llms.md) | paper | A | 3 | done |
| [rag-evaluation](tech/rag-evaluation.md) | [Evaluating Evaluation Measure Stability（Buckley & Voorhees, SIGIR 2000）](notes/rag-evaluation/buckley-voorhees-stability.md) | paper | A | 3 | pass1 |
| [rag-evaluation](tech/rag-evaluation.md) | [Judging LLM-as-a-Judge（MT-Bench, NeurIPS 2023）](notes/rag-evaluation/mt-bench-llm-judge.md) | paper | A | 3 | done |
| [rag-evaluation](tech/rag-evaluation.md) | [LLMs can Accurately Predict Searcher Preferences（Microsoft）](notes/rag-evaluation/thomas-llm-relevance.md) | preprint | A- | 3 | done |
| [rag-evaluation](tech/rag-evaluation.md) | [RAGAS（EACL 2024）](notes/rag-evaluation/ragas.md) | paper | A | 3 | done |
| [rag-evaluation](tech/rag-evaluation.md) | [ARES（NAACL 2024）](notes/rag-evaluation/ares.md) | paper | A | 3 | done |
| [rag-evaluation](tech/rag-evaluation.md) | [Create strong empirical evaluations（Anthropic 公式）](notes/rag-evaluation/anthropic-eval-docs.md) | doc | B+ | 3 | done |
| [summary-tree](tech/summary-tree.md) | [RAPTOR（ICLR 2024）](notes/summary-tree/raptor.md) | paper | A | 2,3 | done |
| [contextual-enrichment](tech/contextual-enrichment.md) | [Contextual Retrieval（Anthropic 公式）](notes/contextual-enrichment/anthropic-contextual-retrieval.md) | doc | B+ | 2,3 | done |
| [contextual-enrichment](tech/contextual-enrichment.md) | [Late Chunking（Jina AI）](notes/contextual-enrichment/late-chunking.md) | preprint | A- | 3 | done |
| [chunk-granularity](tech/chunk-granularity.md) | [Dense X Retrieval（EMNLP 2024）](notes/chunk-granularity/dense-x-retrieval.md) | paper | A | 3 | done |
| [chunk-granularity](tech/chunk-granularity.md) | [Auto Merging Retriever（LlamaIndex 公式）](notes/chunk-granularity/llamaindex-auto-merging.md) | doc | B+ | 3 | done |
| [incremental-update](tech/incremental-update.md) | [pgvector 公式 README](notes/incremental-update/pgvector-index.md) | doc | B+ | 3 | done |
| [japanese-eval](tech/japanese-eval.md) | [JMTEB / JQaRA](notes/japanese-eval/jmteb-jqara.md) | doc | B+ | 3 | done |
