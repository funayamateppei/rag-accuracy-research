---
title: "RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval"
type: paper
url: "https://arxiv.org/abs/2401.18059"
year: 2024
venue: ICLR 2024
authors: [Parth Sarthi, Salman Abdullah, Aditi Tuli, Shubh Khanna, Anna Goldie, Christopher D. Manning]
tier: A
status: done
skipped_reason: null
relevance: 5
goals: [2, 3]
tags: [raptor, summary-tree, clustering, hierarchical-index, collapsed-tree, auto-construction]
tech: [summary-tree]
read_date: 2026-07-14
---

# [RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval](https://arxiv.org/abs/2401.18059)

**LLM-wiki 路線に最も近い査読論文。** 「LLM に要約させて階層構造を自動構築し、それを検索する」を
**実際にベンチマークで測った、数少ないソース。**

## TL;DR

チャンクを**再帰的にクラスタリング → LLM で要約**してツリーを自動構築し、**全階層を検索対象にする**。
**QuALITY で従来 SOTA を 20.3 ポイント上回る**（62.3% → 82.6%、GPT-4 併用）。
**★最重要**: **ツリーを辿る検索（tree traversal）より、ツリーを潰して全ノードから top-k を取る
検索（collapsed tree）のほうが一貫して良かった。**

## 手法（How）

### ツリーの自動構築（人手ゼロ）

1. テキストを **100 トークン**のチャンクに分割
2. **SBERT** で埋め込む
3. **UMAP** で次元削減
4. **GMM（ガウス混合モデル）でソフトクラスタリング** —
   **1 つのチャンクが複数のクラスタに属せる**（ここが重要。木というより DAG に近い）
   - クラスタ数は **BIC（ベイズ情報量規準）**で自動決定
   - **2 段階**（まずグローバルなクラスタ、次にその中でローカルなクラスタ）
5. 各クラスタを **gpt-3.5-turbo で要約**し、それを親ノードにする
6. **クラスタリングが不可能になるまで再帰**

**人手の分類は一切ない**（＝ 達成条件 2 に適合）。

### 2 つの検索方式（★ここが本題）

| 方式 | やり方 |
|---|---|
| **Tree Traversal** | **根から始め、各層で top-k ノードを選び、そこから下に降りていく**（＝「ツリーを移動して検索する」） |
| **Collapsed Tree** | **ツリー全体を平らに潰し、全ノード（葉も要約も区別なく）から類似度で top-k を取る**（トークン上限まで） |

## 結果・数値（Evidence）

### 精度

| ベンチマーク | RAPTOR | ベースライン | 差 |
|---|---|---|---|
| **QuALITY**（精度） | **82.6%**（+ GPT-4） | 従来 SOTA（CoLISA）**62.3%** | **+20.3 ポイント** |
| **QASPER**（F-1） | **55.7%**（+ GPT-4） | DPR + GPT-4 **53.0%** / BM25 + GPT-4 **50.2%** | **+2.7 / +5.5 ポイント** |
| **NarrativeQA**（METEOR） | **19.1**（+ UnifiedQA） | 再帰要約ベースライン **10.6** | +8.5 |

**QuALITY の +20.3 ポイントが目を引くが、QASPER では DPR に対して +2.7 ポイントに留まる。**
**効果量はベンチマークによって大きく違う。**

### ★ツリーを辿る vs ツリーを潰す

> **"collapsed tree approach consistently performs better"**
> （QASPER の 20 ストーリーで、**2,000 トークン（≒ 20 ノード）の collapsed tree が、
> 試したすべての設定で tree traversal を上回った**）

**＝ 要約ツリーを作った当人たちが、「ツリーを辿るな、潰して全部から取れ」と言っている。**

**価値があるのは「階層的な要約ノードが索引に存在すること」であって、
「階層を辿って降りていく検索動作」ではない**、と読める。

### 構築コスト

- **"RAPTOR scales linearly in terms of both build time and token expenditure"**
  （**構築時間もトークン消費も文書長に対して線形**。図 5 は 78,000 トークンまでの線形性を示す）
- **圧縮率は平均 72%**（要約は子ノードの長さの 28% になる）

## 信頼性評価（Assess）

- **tier の根拠**: **A**。ICLR 2024（査読あり）。著者に Christopher D. Manning（Stanford）
- **実験設計の偏り**: 自手法が勝つ実験だが、**自分に不利な結果（tree traversal が負ける）も
  そのまま報告している**点は誠実
- **限界**: ベンチマークは**英語の長文 QA**（物語・論文）。
  **業務文書・日本語での再現性は不明**

## 達成条件との関係

- **条件 2（登録者ゼロ分類）**: **完全に適合。** クラスタリングも要約も全自動で、人手の分類は不要
- **条件 3（精度）**: **この路線で唯一、ちゃんとした数値がある**
  （QuALITY +20.3pt、ただし QASPER では +2.7pt）
- **更新・削除**: **★致命的な空白。論文は増分更新について一切論じていない。**
  静的なコーパスに対する 1 回きりのツリー構築を前提としている。
  **文書を 1 件追加したときにツリーをどうするかは、書かれていない**

## Agentic RAG（ADK）との関係

- **collapsed tree が勝つということは、「エージェントが階層を辿る」動作は不要かもしれない**
  ということ。**要約ノードを含む全ノードに対する 1 回のベクトル検索で足りる**
- ただし RAPTOR はエージェントを使っていない（単発検索の実験）。
  **エージェントが多段で掘る場合にどうなるかは、この論文の対象外**

## 疑問・未解決

- **増分更新が書かれていない。** 文書が随時追加される業務システムで、
  **1 件追加のたびにクラスタリングと要約をやり直すのか？** ここが実運用の最大の壁
- **GMM のソフトクラスタリングは、文書が増えるとクラスタ構造自体が変わる**はず。
  **既存の要約ノードは作り直しになるのでは？**（論文は無言）
- 効果量が QuALITY（+20.3pt）と QASPER（+2.7pt）で 1 桁違う。**この差の条件が分からない**
