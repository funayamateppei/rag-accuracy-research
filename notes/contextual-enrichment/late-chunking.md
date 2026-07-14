---
title: "Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models"
type: preprint
url: "https://arxiv.org/abs/2409.04701"
year: 2024
venue: arXiv（Jina AI）
authors: [Michael Günther, Isabelle Mohr, et al. (Jina AI)]
tier: A-
status: done
skipped_reason: null
relevance: 4
goals: [3]
tags: [late-chunking, long-context-embedding, mean-pooling, beir, jina]
tech: [contextual-enrichment]
read_date: 2026-07-14
---

# [Late Chunking](https://arxiv.org/abs/2409.04701)

**Contextual Retrieval と同じ問題を、LLM を使わずに解こうとする手法。**

## TL;DR

**先に文書全体を長文脈埋め込みモデルに通し、トークン埋め込みを得てから、
チャンク境界で区切って平均プーリングする**（＝ 分割を「後（late）」にやる）。
**LLM 呼び出しが不要。** 効果は **BEIR で平均 +3.63%（相対）/ +1.9 ポイント（絶対）**と、
**Contextual Retrieval（−35% の失敗率削減）に比べると控えめ。**

## 手法（How）

**通常のチャンキング**: 文書を切る → **各チャンクを個別に埋め込む**
→ **チャンク間の文脈が失われる**（「その市は」が何を指すか分からなくなる）

**Late Chunking**: **文書全体を長文脈モデル（8,192 トークン）に通す**
→ **全トークンの埋め込みを得る**（この時点で文脈は全トークンに乗っている）
→ **チャンク境界で区切って平均プーリング**する

**＝ 分割は「transformer の後、平均プーリングの直前」に行う。**
論文いわく "chunking applied after the transformer model and just before mean pooling"。

**LLM に文脈を書かせる必要がない**（ここが Contextual Retrieval との最大の違い）。

## 結果・数値（Evidence）

### BEIR（nDCG@10）— 文単位の境界（5 文 / チャンク）

| データセット | 素のチャンキング | Late Chunking |
|---|---|---|
| SciFact | 64.7% | **65.2%** |
| NFCorpus | 28.3% | **30.0%** |
| FiQA | 30.4% | **33.9%** |
| TRECCOVID | 66.5% | **66.6%** |

- **3 モデル × 4 データセットの平均で、相対 +3.63%（絶対 +1.9 ポイント）**
- 固定長の境界では **相対 +3.46%（絶対 +1.8 ポイント）**

### 効く条件

- **チャンクが小さいほど効く**（文脈の欠落が深刻になるため）
- **長い文書ほど効く**

### 使用モデル

`jina-embeddings-v2-small`（**8,192 トークン文脈**）、`jina-embeddings-v3`、`nomic-embed-text-v1`

### Contextual Retrieval との比較

論文の Table 4 で比較しており、**類似度スコアは同程度**としたうえで、
**Late Chunking の利点は「追加の LLM を必要としない」こと**だと主張している。

## 信頼性評価（Assess）

- **tier の根拠**: **A-**（arXiv プレプリント、未査読）。ただし **BEIR という公開ベンチマークで
  数値を出している**点は Contextual Retrieval より強い（あちらはベンチマーク名を明示していない）
- **実験設計の偏り**: **Jina AI は長文脈埋め込みモデルを売っている会社。**
  「長文脈モデルを使え」という結論は自社製品に有利。
  **手法の前提として 8,192 トークンの長文脈埋め込みモデルが必須**である点に注意
- **効果量の比較に注意**: **Late Chunking（+1.9pt on nDCG@10）と
  Contextual Retrieval（検索失敗率 −35%）は指標が違うので直接比較できない。**
  **「どちらが強いか」を判定できるソースは無い**

## 達成条件との関係

- **条件 2（登録者ゼロ分類）**: 適合。人手ゼロ
- **条件 3（精度）**: **+1.9 ポイント（nDCG@10）。控えめだが、公開ベンチで測られている**
- **更新・削除**: チャンク単位で完結。**LLM 呼び出しが無い分、インジェストは軽い**

## Agentic RAG（ADK）との関係

- **完全にインデックス側**。検索側の変更は不要

## 疑問・未解決

- **長文脈埋め込みモデル（8,192 トークン）が前提。** 使う埋め込みモデルを縛られる
- **文書が 8,192 トークンを超えたらどうするのか**（論文は明示的に扱っていない）
- **Contextual Retrieval とどちらが良いか**は、**同一条件で比較したソースが無い**
- **日本語での効果は不明**
