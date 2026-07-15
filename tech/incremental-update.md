---
title: "増分更新（文書を 1 件足したとき、何が再計算になるか）"
type: tech
genre: A3
goals: [2, 3]
sources: [pgvector-index, raptor, karpathy-llm-wiki, anthropic-contextual-retrieval, llamaindex-auto-merging]
tags: [incremental-update, reindex, operations, hnsw]
updated: 2026-07-14
---

# 増分更新（文書 1 件の追加で、何が再計算になるか）

**この論点は 1 つのソースには存在しない。** 各手法のノートから、**更新の挙動だけを縦に抜き出した**もの。

## なぜこれが決定的か

**顧客は文書を貯め続ける。** 「1 文書追加のたびに全体を作り直す」手法は、
**どれだけ精度が高くても運用が破綻する。**

## 結論: 3 つの層に分かれる

```mermaid
flowchart TD
    A["文書を 1 件追加する"]
    A --> L1["① ベクトル索引の層<br/>（pgvector / HNSW）"]
    A --> L2["② チャンク内で閉じる派生物<br/>（文脈前置・親子・命題化）"]
    A --> L3["③ 文書横断の派生物<br/>（要約ツリー・wiki・グラフ）"]
    L1 --> R1["✅ 挿入するだけ<br/>HNSW は訓練不要"]
    L2 --> R2["✅ その文書だけ処理<br/>既存への影響ゼロ"]
    L3 --> R3["❌ 影響が全体に及ぶ<br/>（しかも文献が無言）"]
    style R1 fill:#1a6b3c,color:#fff
    style R2 fill:#1a6b3c,color:#fff
    style R3 fill:#8b1a1a,color:#fff
```

## 証拠テーブル

| 層 | 手法 | 1 文書追加時に起きること | 出典 |
|---|---|---|---|
| **① 索引** | **pgvector / HNSW** | **挿入するだけ。** HNSW は**訓練ステップが無く、空のテーブルにも索引を作れる**。README は「データが増えたら作り直せ」とは書いていない | [pgvector-index](../notes/incremental-update/pgvector-index.md)（B+） |
| ① 索引 | pgvector / IVFFlat | **「データが入ってから索引を作れ」**（クラスタの学習が要る） | 同上 |
| **② チャンク内** | **Contextual Retrieval** | **その文書のチャンクに文脈を生成して足すだけ。既存チャンクの再計算は不要** | [anthropic-contextual-retrieval](../notes/contextual-enrichment/anthropic-contextual-retrieval.md)（B+） |
| ② チャンク内 | Late Chunking | 同上（LLM 呼び出しすら不要） | [late-chunking](../notes/contextual-enrichment/late-chunking.md)（A-） |
| ② チャンク内 | **親子チャンク / auto-merging** | **その文書の階層を作るだけ。文書内で閉じる** | [llamaindex-auto-merging](../notes/chunk-granularity/llamaindex-auto-merging.md)（B+） |
| ② チャンク内 | proposition 化 | その文書を分解し直すだけ | [dense-x-retrieval](../notes/chunk-granularity/dense-x-retrieval.md)（A） |
| **③ 文書横断** | **RAPTOR（要約ツリー）** | **★論文は増分更新を一切論じていない。** 静的コーパスへの 1 回きりの構築が前提 | [raptor](../notes/summary-tree/raptor.md)（A） |
| ③ 文書横断 | **LLM-Wiki** | **1 ソースの投入で 10〜15 ページが書き換わる**（Karpathy）。**削除・撤回の手順は記載なし** | [karpathy-llm-wiki](../notes/llm-wiki/karpathy-llm-wiki.md)（B） |

## ★ここが最大の空白

**③ の層（文書横断の派生物）について、増分更新を論じた一次情報を 1 つも見つけられていない。**

- **RAPTOR は GMM でクラスタリングする。** 文書を足せば**チャンクの集合が変わり、
  クラスタ構造そのものが変わるはず**。**既存の要約ノードは作り直しになるのでは？**
  **論文は無言。**（⚠ この推測は Claude のものであり、論文はこの問いを立てていない）
- **LLM-Wiki は「1 ソースで 10〜15 ページ書き換わる」と明言している。**
  **これは仕様であって、バグではない**（wiki は統合されるべきものだから）。
  だが**削除・撤回時に、統合済みの知識をどう取り除くかは書かれていない**

## 実務的な含意（⚠ Claude の整理。ソースの主張ではない）

- **② の層の手法（文脈前置・親子チャンク・命題化）は、更新に強い。**
  **1 文書の追加が既存文書に影響しない**からである
- **③ の層の手法（要約ツリー・wiki）は、精度で魅力的だが、更新の代償が文献上わかっていない**
- **①（pgvector）は、この論点においては制約にならない**

## 未解決（未調査）

- **HNSW に大量挿入・削除を繰り返したとき、recall はどう劣化するのか**（pgvector README は無言）
- **RAPTOR 型ツリーの増分更新を扱った研究は存在するのか**（未調査）
- **LLM-Wiki における「ソースの撤回」の手順**（どのソースにも無い）
