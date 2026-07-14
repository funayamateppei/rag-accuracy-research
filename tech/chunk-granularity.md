---
title: "検索の粒度と親子チャンク（small-to-big / auto-merging / proposition）"
type: tech
genre: A3
goals: [2, 3]
sources: [dense-x-retrieval, llamaindex-auto-merging]
tags: [granularity, parent-child, auto-merging, proposition, small-to-big]
updated: 2026-07-14
---

# 検索の粒度と親子チャンク

ソース: [`notes/chunk-granularity/`](../notes/chunk-granularity/)

- [dense-x-retrieval](../notes/chunk-granularity/dense-x-retrieval.md) — Dense X Retrieval（EMNLP 2024, tier A）
- [llamaindex-auto-merging](../notes/chunk-granularity/llamaindex-auto-merging.md) — LlamaIndex 公式（tier B+）

> **Layout Parser の見出し階層をどう使うかは、最終的にこの論点に帰着する。**

## 一言定義

**「検索する単位」と「LLM に渡す単位」を分ける**という考え方。

- **小さく検索する** — 細かい単位のほうがベクトルの意味が濃く、当たりやすい
- **大きく渡す** — 断片だけ渡すと LLM が答えられないので、親（節・章）ごと渡す

## 解く問題

**チャンクサイズのジレンマ。**

```mermaid
flowchart LR
    A["チャンクを大きくする"] --> A1["文脈は保たれる"]
    A --> A2["だがベクトルの意味が薄まり<br/>検索で当たりにくい"]
    B["チャンクを小さくする"] --> B1["検索で当たりやすい"]
    B --> B2["だが断片だけでは<br/>LLM が答えられない"]
    A2 --> C["解: 検索単位と<br/>生成単位を分ける"]
    B2 --> C
    style C fill:#1a6b3c,color:#fff
```

## 2 つのアプローチ

| 手法 | やり方 |
|---|---|
| **Proposition（Dense X）** | **原子的な事実 1 つ**まで細かく分解して索引する。LLM に分解させる |
| **Auto-Merging（LlamaIndex）** | **階層を作り**（2048 / 512 / 128 トークン）、**葉で検索 → 同じ親の子が閾値を超えて取れたら親に置き換える** |

## 証拠テーブル

| ソース | tier | 主張 | 効果量（ベンチマーク / ベースライン併記） | 前提条件 |
|---|---|---|---|---|
| dense-x-retrieval | A | **細かい単位ほど検索精度が上がる** | **Recall@20: passage 62.8 → sentence 66.1 → proposition 70.5**（教師なし Contriever）。**passage 比で平均 +10.1pt** | **教師なし検索器**の場合 |
| dense-x-retrieval | A | **ただし検索器が強いほど利得は減る** | **教師あり（DPR）では passage 比 +2.2pt のみ**（69.5 → 72.2） | **検索器の強さに依存** |
| dense-x-retrieval | A | 同じトークン予算での QA 精度も上がる | **EM@100 語: passage 14.0 → proposition 21.8**（相対 50〜55% 改善、教師なし） | トークン予算固定 |
| dense-x-retrieval | A | **★珍しいエンティティほど効く** | **EntityQuestions で Recall@5 が相対 17〜25% 改善**。エンティティの出現頻度が下がるほど優位が拡大 | 検索器が学習時に見ていないデータで特に有効 |
| llamaindex-auto-merging | B+ | 親子チャンクの実装 | **公式評価では効果が確認できていない**（Correctness **4.27 vs 4.21**、Semantic Similarity **0.96 vs 0.96**、pairwise **0.525**＝ほぼ引き分け） | **評価の規模・条件が不明** |

## ★2 ソースの緊張関係（重要）

**同じ「粒度」の話なのに、示唆が逆に見える。**

| | Dense X（A） | LlamaIndex（B+） |
|---|---|---|
| 結論 | **細かくすると効く（+10.1pt）** | **親子にしても効果が見えない（4.27 vs 4.21）** |

**対立の条件仮説（未検証）**:

- **測っているものが違う。** Dense X は**検索精度（Recall）**、LlamaIndex は**最終回答の品質**。
  **検索で当たりが増えても、最終回答が変わらないなら差は出ない**（そもそも文脈が足りていた可能性）
- **分割方法が違う。** Dense X は**意味的に分解**（LLM が命題化）、
  LlamaIndex は**機械的にトークン数で分割**（2048 / 512 / 128）。
  **意味の境界を無視した分割では、親子にしても効かないのかもしれない**
- **★これは Layout Parser にとって重要な示唆になりうる。**
  **Layout Parser は「意味的な境界（節・章）」を出せる。**
  機械的なトークン分割ではなく、**意味の境界で親子を作れば違う結果になる可能性がある。**
  **⚠ ただしこれを検証したソースは無い。Claude の推測である**

## コスト

- **Proposition 化**: **LLM 呼び出しが必要**（分解のため）。**具体的なコストは未確認**
- **Auto-Merging**: **LLM 不要**。階層に切るだけ。**インジェストコストはほぼゼロ**

## 更新・削除の挙動

**両者とも文書単位で完結する。**
1 文書の追加は、その文書を分解 / 階層化するだけ。**既存文書への影響はゼロ。**

**★これは [`tech/summary-tree.md`](summary-tree.md)（RAPTOR）との決定的な違い。**
RAPTOR は文書横断でクラスタリングするため 1 件追加の影響が全体に及ぶが、
**親子チャンクは文書内で閉じる。**

## Agentic RAG（ADK）との関係

- **親子関係は `parentId` 1 カラムで表現できる。** Postgres と相性が良い
- **エージェントへのツール露出**: 「子で検索する」「親を展開する」という 2 つの関数に分けられる
  （[`tech/agent-skills.md`](agent-skills.md) の `list` → `load` と同じ形）。
  ⚠ **これは Claude の設計案であり、ソースの主張ではない**

## 反証・限界

1. **LlamaIndex 公式の評価で、親子チャンクの効果が出ていない**（4.27 vs 4.21）。
   **自社機能に不利な数値を公式が出している**点は重い。
   ただし**評価の規模・条件が不明**なので、「効かない証拠」としても弱い
2. **Dense X の利得は検索器の強さに依存する**（教師なし +10.1pt → 教師あり +2.2pt）。
   **強い埋め込みモデルを使うなら、粒度を細かくする利得は小さくなる**
3. **proposition 化には LLM コストがかかる**（数値は未確認）
4. **業務文書で「原子的な事実」に分解できるのか**は不明（表・図・条件付き記述が多い）
5. **日本語での効果は、どちらのソースも述べていない**

## 未解決

- **意味的な境界（Layout Parser の節・章）で親子を作ったらどうなるか。**
  **誰も測っていない。** 上記の「対立の条件仮説」の中核
- **LlamaIndex の閾値（何個の子が取れたら親に昇格するか）のデフォルト値**が未確認
- **Dense X と RAPTOR の関係**: RAPTOR は要約ノードを索引に足し、Dense X は原文を細かく割る。
  **両方やったらどうなるかは誰も測っていない**
