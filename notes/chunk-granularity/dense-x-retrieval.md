---
title: "Dense X Retrieval: What Retrieval Granularity Should We Use?"
type: paper
url: "https://arxiv.org/abs/2312.06648"
year: 2024
venue: EMNLP 2024
authors: [Tong Chen, Hongwei Wang, Sihao Chen, et al.]
tier: A
status: done
skipped_reason: null
relevance: 5
goals: [3]
tags: [granularity, proposition, chunk-size, small-to-big, recall]
tech: [chunk-granularity]
read_date: 2026-07-14
---

# [Dense X Retrieval: What Retrieval Granularity Should We Use?](https://arxiv.org/abs/2312.06648)

**「検索の単位はどれくらいの大きさが良いか」を正面から測った査読論文。**
親子チャンク・small-to-big の設計を考えるときの土台。

## TL;DR

検索の単位を **passage（段落）→ sentence（文）→ proposition（命題）**と細かくしていくと、
**細かいほど検索精度が上がる**。**Recall@20 は passage 比で平均 +10.1 ポイント**（教師なし検索器）。
**しかも効果は「珍しいエンティティを含む問い」で特に大きい。**

**proposition** = 「文中の原子的な事実 1 つ」を独立した文として書き直したもの。

## 手法（How）

同じコーパスを 3 つの粒度で索引化し、同じ検索器で比較する。

| 粒度 | 単位 |
|---|---|
| **Passage** | 段落（従来の標準） |
| **Sentence** | 文 |
| **Proposition** | **原子的な事実 1 つ**（LLM に分解させる。文脈を補って独立して読める形にする） |

## 結果・数値（Evidence）

### 検索精度（Recall@5 / Recall@20）

**教師なし検索器（Contriever）**

| 粒度 | R@5 | R@20 |
|---|---|---|
| Passage | 43.0 | 62.8 |
| Sentence | 47.3 | 66.1 |
| **Proposition** | **52.7** | **70.5** |

**教師あり検索器（DPR）**

| 粒度 | R@5 | R@20 |
|---|---|---|
| Passage | 57.3 | 69.5 |
| Sentence | 59.2 | 71.0 |
| **Proposition** | **59.9** | **72.2** |

> **"The average improvement over passage-based retrieval of Recall@20 is
> +10.1 on unsupervised dense retrievers and +2.2 on supervised retrievers."**

**★重要**: **教師なしでは +10.1 ポイント、教師ありでは +2.2 ポイント。**
**検索器が強いほど、粒度を細かくする利得は小さくなる。**

### 下流の QA 精度（EM、トークン予算を固定して比較）

**同じトークン数を LLM に渡すという条件で比較する**（＝ 細かい単位なら、
同じ予算でより多くの「当たり」を詰め込める）。

| 予算 | Passage | Sentence | Proposition |
|---|---|---|---|
| **100 語** | 14.0 | 17.6 | **21.8** |
| **500 語** | 25.6 | 28.1 | **31.3** |

教師なし検索器で **EM@100 が +5.9 〜 +7.8 ポイント（相対 50〜55% の改善）**。

### ★効く条件（ここが一番の知見）

- **検索器が学習時に見ていないデータセットで、特に効く**
- **EntityQuestions で Recall@5 が相対 17〜25% 改善**
- **「珍しいエンティティ（long-tail）を問う質問」ほど、proposition の優位が大きくなる**
  （エンティティの出現頻度が下がるほど、passage との差が開く）

> **"Finer-grained retrieval units of proposition can be a simple and orthogonal strategy
> for improving the generalization of dual encoders."**

## 信頼性評価（Assess）

- **tier の根拠**: **A**。EMNLP 2024 の査読論文
- **実験設計の偏り**: proposition を提案する側の論文だが、
  **教師あり検索器では利得が小さい（+2.2pt）ことも正直に報告している**
- **重要な限界**: **proposition の生成には LLM が必要**（コストの記載が本ノートでは未確認）。
  **また、細かくすると「文脈が失われる」問題が出るはずだが、
  それを補うために proposition は「独立して読める形」に書き直される**

## 達成条件との関係

- **条件 2（登録者ゼロ分類）**: 適合。LLM が自動で分解する
- **条件 3（精度）**: **粒度を細かくすると Recall が上がる。効果量は検索器の強さに依存する**
- **更新・削除**: チャンク単位で完結（文書単位で分解し直せばよい）

## Agentic RAG（ADK）との関係

- **インデックス側の話。** ただし**「検索の単位」と「LLM に渡す単位」を分けるべき**という含意があり、
  **親子チャンク（small-to-big）の設計根拠**になる

## 疑問・未解決

- **proposition 化の LLM コスト**が本ノートでは未確認
- **日本語で同じ効果が出るか**は不明
- **業務文書（手順書・仕様書）で「原子的な事実」に分解できるのか**（物語や QA と違い、
  表・図・条件付きの記述が多い）
