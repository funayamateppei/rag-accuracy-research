# rag-accuracy-research

RAG（Retrieval-Augmented Generation）の**精度向上**に関する技術・設計・論文をまとめるリポジトリ。

「リランキング」だけでなく、その手前にある**ファイル / チャンクの管理方法・データ設計**まで含めて、
検索精度と回答品質を上げるための知見を体系的に整理することを目的とする。

## スコープ

- **Ingestion / チャンク設計** — ドキュメント分割、チャンクサイズ、オーバーラップ、階層化（親子チャンク）、メタデータ設計
- **Retrieval** — ベクトル検索、ハイブリッド検索（BM25 + dense）、クエリ変換（HyDE, multi-query, step-back）
- **Reranking** — cross-encoder、LLM reranker、RRF（Reciprocal Rank Fusion）
- **File / Knowledge 管理** — ファイル単位の版管理、更新・削除の反映、メタデータによる絞り込み、権限
- **Evaluation** — retrieval / generation の評価指標（recall@k, MRR, nDCG, faithfulness, answer relevancy）

## ディレクトリ構成

```
papers/   論文サーベイ（1論文1ファイル）
notes/    技術メモ・実験ログ・比較検討
docs/     設計ドキュメント（アーキテクチャ、データ管理方針）
```

## 論文の記録フォーマット

`papers/` 配下は 1 論文 1 Markdown。テンプレートは以下。

```markdown
# <論文タイトル>

- **著者 / 年**:
- **リンク**: (arXiv / DOI)
- **カテゴリ**: chunking | retrieval | reranking | management | eval

## 要点（3行）

## 手法

## RAG精度への効果 / 適用できる場面

## 自分のプロジェクトへの示唆
```

## サーベイ対象の起点（メモ）

- Reranking: cross-encoder, ColBERT / ColBERTv2, RankGPT, RRF
- Retrieval: HyDE, Self-RAG, RAG-Fusion, Contextual Retrieval (Anthropic)
- Chunking / management: Late Chunking, Contextual Retrieval, GraphRAG
- Eval: RAGAS, ARES, BEIR
