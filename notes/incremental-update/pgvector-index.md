---
title: "pgvector 公式 README（HNSW / IVFFlat の索引と更新）"
type: doc
url: "https://github.com/pgvector/pgvector"
year: 2026
venue: pgvector 公式（GitHub README）
authors: [Andrew Kane]
tier: B+
status: done
skipped_reason: null
relevance: 5
goals: [3]
tags: [pgvector, hnsw, ivfflat, incremental-update, index]
tech: [incremental-update]
read_date: 2026-07-14
---

# [pgvector 公式 README](https://github.com/pgvector/pgvector)

**「文書を追加したら索引はどうなるのか」の、最も下の層の答え。**

## TL;DR

**ベクトル索引そのものは、増分更新の障害にならない。**
**HNSW は「訓練ステップが無い」ため、データが空でも索引を作れる**（＝ 後から挿入できる）。
**IVFFlat は「データが入ってから索引を作れ」**とされる（クラスタの学習が要るため）。

## 主張（What）— 公式の記述

### HNSW vs IVFFlat

| | HNSW | IVFFlat |
|---|---|---|
| **クエリ性能** | **良い**（速度と recall のトレードオフで優れる） | 劣る |
| **構築時間** | **遅い** | **速い** |
| **メモリ** | **多い** | **少ない** |
| **訓練ステップ** | **無い**（"no training step like IVFFlat"）→ **データが無くても索引を作れる** | **ある**（クラスタ数 `lists` を決めて学習する） |

> HNSW: *"has better query performance than IVFFlat (in terms of speed-recall tradeoff),
> but has slower build times and uses more memory"*

> IVFFlat: **"Create the index _after_ the table has some data"**（＝ データを入れてから索引を作れ）

### 増分挿入について

- **HNSW は訓練が不要なので、空のテーブルにも索引を作れる**（＝ **後から挿入していける**）
- **README は「データが増えたら索引を作り直せ」とは書いていない**
- ただし **"Like other index types, it's faster to create an index after loading your initial data"**
  （最初のデータを入れてから索引を作るほうが**速い**、という性能上の話）
- **"Vacuuming can take a while for HNSW indexes. Speed it up by reindexing first"**
  （VACUUM が遅いときは REINDEX が有効、という運用上の注意）

> ⚠ **README は「HNSW が増分挿入を完全にサポートする」と明示的には書いていない。**
> **「訓練ステップが無い」「空でも作れる」という記述からの推論である。**

## 信頼性評価（Assess）

- **tier の根拠**: **B+**。**pgvector の挙動については公式 README が最上位のソース**
- **限界**: **README は簡潔で、増分挿入時の recall 劣化については何も述べていない**
  （HNSW は挿入を繰り返すとグラフの品質が落ちうる、というのは一般論として知られるが、
  **それを述べたソースを本リポジトリはまだ読んでいない**）

## 達成条件との関係

- **条件 3（精度）**: 索引方式の選択が recall に影響する（HNSW のほうが速度-recall で優れる）
- **更新・削除**: **★ここが本題。ベクトル索引の層では、増分更新は問題にならない。**
  **問題になるのは「索引の上に載せた派生構造」**
  （要約ツリー / wiki / グラフ）**のほうである**

## 疑問・未解決

- **HNSW に大量挿入を繰り返したとき、recall はどう劣化するのか**（README は無言）
- **削除（DELETE）した場合、HNSW のグラフはどうなるのか**（README は無言。VACUUM の言及のみ）
- **これらを測ったソースが要る**（未調査）
