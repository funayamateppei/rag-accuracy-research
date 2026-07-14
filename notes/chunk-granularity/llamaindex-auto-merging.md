---
title: "Auto Merging Retriever（LlamaIndex 公式ドキュメント）"
type: doc
url: "https://developers.llamaindex.ai/python/examples/retrievers/auto_merging_retriever/"
year: 2026
venue: LlamaIndex 公式ドキュメント
authors: [LlamaIndex]
tier: B+
status: done
skipped_reason: null
relevance: 5
goals: [3]
tags: [auto-merging, parent-child, hierarchical-node-parser, small-to-big]
tech: [chunk-granularity]
read_date: 2026-07-14
---

# [Auto Merging Retriever](https://developers.llamaindex.ai/python/examples/retrievers/auto_merging_retriever/)

**親子チャンク（small-to-big）の代表的な実装。** そして——
**公式ドキュメント自身の評価で、ベースラインとほぼ差が出ていない。**

## TL;DR

**小さい子チャンクで検索し、同じ親を持つ子が一定数ヒットしたら、それらを親チャンクに置き換える**
（auto-merging）。**断片が散らばるのを防ぎ、まとまった文脈を LLM に渡す**のが狙い。
**ただし公式ドキュメントの評価では、ベースライン（素の検索）とほぼ同等の結果しか出ていない。**

## 手法（How）

### HierarchicalNodeParser（親子の作り方）

**デフォルトで 3 階層に切る。**

| 階層 | チャンクサイズ |
|---|---|
| **Level 1（親）** | **2,048 トークン** |
| **Level 2（中間）** | **512 トークン** |
| **Level 3（葉）** | **128 トークン** |

**各子ノードは親への参照を持つ**（＝ `parentId`。RDB でそのまま表現できる形）。

### AutoMergingRetriever（統合のロジック）

1. **葉ノード（最小チャンク）に対してベクトル検索**する
2. **同じ親を参照する葉が「閾値」を超えて取れたら、その子たちを親ノードに置き換える**
   > *"recursively merges subsets of leaf nodes that reference a parent node beyond a given threshold"*
3. 再帰的に上位へ統合する

**例（ドキュメント中）**: 葉を 6 個取ったら、そのうち **4 個が 1 つの親に統合**され、
最終的な結果は **3 ノード**になった。

## 結果・数値（Evidence）

**★公式ドキュメント自身が載せている評価結果。**

| 指標 | Auto-Merging | ベースライン（素の検索） |
|---|---|---|
| **Correctness** | **4.27** | **4.21** |
| **Semantic Similarity** | **0.96** | **0.96** |
| **Pairwise 比較スコア** | **0.525**（≒ 引き分け） | — |

**＝ ほぼ差が無い。**

**⚠ この評価の条件（データセット・件数・判定者）は本ノートでは未確認。**
**サンプルが小さければ、この差（4.27 vs 4.21）は誤差の範囲である可能性が高い。**

## 信頼性評価（Assess）

- **tier の根拠**: **B+**。**LlamaIndex 公式**。
  **API の正確な挙動（デフォルトのチャンクサイズ、統合ロジック）については最上位のソース**
- **重要**: **自社機能を宣伝する立場にありながら、「ベースラインとほぼ同等」という
  自分に不利な数値を出している。** これは信頼できる部類の記述
- **限界**: **評価の規模・条件が不明。** 「差が無い」ことの証拠としても弱い

## 達成条件との関係

- **条件 2（登録者ゼロ分類）**: 適合。階層は機械的に切るだけ（人手不要）
- **条件 3（精度）**: **公式評価では効果が確認できていない**（4.27 vs 4.21、pairwise 0.525）
- **更新・削除**: **文書単位で完結。** 1 文書の追加は、その文書の階層を作るだけ

## Agentic RAG（ADK）との関係

- **索引側で親子を持ち、検索時に統合する。**
  親子関係は `parentId` で表現できるので、**RDB（Postgres）と相性が良い**
- **Layout Parser の見出し階層と接続しうる**（LlamaIndex は機械的にサイズで切っているが、
  **意味的な境界（節・章）で切れるなら、より自然な親子になるはず**）。
  ⚠ **ただしこれは Claude の推測であり、ドキュメントは何も言っていない**

## 疑問・未解決

- **「閾値」のデフォルト値が本ノートでは未確認**（何個の子が取れたら親に昇格するのか）
- **公式評価で差が出ていないのはなぜか。**
  - 評価データが小さすぎる？
  - 統合しても LLM の回答は変わらない？（そもそも文脈が足りていた？）
  - **チャンクサイズを機械的に切っている（意味的な境界を無視している）から？**
- **これは「親子チャンクは効かない」証拠になるのか、「この実装・この評価では差が出なかった」
  だけなのか。** 判断するには追試が要る
