---
title: "埋め込み前のチャンク・エンリッチ（文脈の前置 / Late Chunking）"
type: tech
genre: A5
goals: [2, 3]
sources: [anthropic-contextual-retrieval, late-chunking]
tags: [contextual-retrieval, late-chunking, chunk-enrichment, hybrid-search]
updated: 2026-07-14
---

# 埋め込み前のチャンク・エンリッチ

ソース: [`notes/contextual-enrichment/`](../notes/contextual-enrichment/)

- [anthropic-contextual-retrieval](../notes/contextual-enrichment/anthropic-contextual-retrieval.md) — Anthropic 公式（tier B+）
- [late-chunking](../notes/contextual-enrichment/late-chunking.md) — Jina AI（tier A-）

## 一言定義

**チャンクを埋め込む前に、そのチャンクが「文書全体のどこに位置づくか」の情報を持たせる。**
2 つの流派がある。

| 流派 | やり方 | LLM 呼び出し |
|---|---|---|
| **Contextual Retrieval**（Anthropic） | **LLM に文脈を 1〜2 文で書かせ、チャンクの先頭に前置する** | **必要** |
| **Late Chunking**（Jina） | **文書全体を長文脈モデルに通してから、チャンク境界で平均プーリングする** | **不要** |

## 解く問題

**チャンクを単独で埋め込むと、文脈が消える。**

> 「**その会社の売上は前四半期比で 3% 増加した**」
> → どの会社の、いつの話か分からない。だから検索で引けない

## 仕組み

```mermaid
flowchart TD
    subgraph CR["Contextual Retrieval（LLM を使う）"]
        A1["チャンク"] --> A2["LLM に<br/>『文書全体の中での位置づけ』<br/>を書かせる"]
        A2 --> A3["文脈 + チャンク<br/>を埋め込む"]
    end
    subgraph LC["Late Chunking（LLM を使わない）"]
        B1["文書全体"] --> B2["長文脈モデル（8,192トークン）<br/>に丸ごと通す"]
        B2 --> B3["全トークンの埋め込み"]
        B3 --> B4["チャンク境界で<br/>平均プーリング"]
    end
```

## 証拠テーブル

**⚠ 2 つは指標が違うので、直接比較できない。**

| ソース | tier | 主張 | 効果量（ベンチマーク / ベースライン併記） | 前提条件 |
|---|---|---|---|---|
| anthropic-contextual-retrieval | B+ | 文脈を前置すると検索失敗が減る | **top-20 検索失敗率 5.7% → 3.7%（−35%）**。**+ Contextual BM25 で 2.9%（−49%）**。**+ リランキングで 1.9%（−67%）** | **ベンチマーク名が明示されていない**（コードベース / 小説 / arXiv 論文 等） |
| anthropic-contextual-retrieval | B+ | コストは安い | **文書 100 万トークンあたり $1.02**（1 回限り、プロンプトキャッシュ利用時、Claude 3 Haiku） | 自社モデル前提 |
| late-chunking | A- | 分割を後にすると精度が上がる | **BEIR nDCG@10 で平均 +3.63%（相対）/ +1.9 ポイント（絶対）**。例: FiQA 30.4% → 33.9% | **8,192 トークンの長文脈埋め込みモデルが必須**。Jina は当該モデルの販売元 |
| late-chunking | A- | LLM が不要 | 定量評価なし（コスト比較の数値は無い） | — |
| late-chunking | A- | 効く条件 | **チャンクが小さいほど、文書が長いほど効く** | — |

**両者の関係**: Late Chunking の論文が Contextual Retrieval を比較対象として挙げ、
**「類似度スコアは同程度だが、こちらは追加の LLM が要らない」**と主張している。
**ただし同一条件での精度比較は、どちらのソースも行っていない。**

## コスト

| 手法 | インジェスト時 |
|---|---|
| **Contextual Retrieval** | **LLM 呼び出しが全チャンク分。$1.02 / 100 万トークン**（プロンプトキャッシュ前提） |
| **Late Chunking** | **LLM 呼び出しゼロ。** 埋め込み計算のみ（ただし文書全体を長文脈モデルに通す） |

## 更新・削除の挙動

**両者とも、チャンク単位で完結する。**
1 文書の追加は、**その文書のチャンクだけ**を処理すればよい。**既存チャンクの再計算は不要。**

**★これは [`tech/summary-tree.md`](summary-tree.md)（RAPTOR）や
[`tech/llm-wiki.md`](llm-wiki.md) との決定的な違い。**
あちらは 1 文書の追加でツリー / wiki の広範囲が影響を受けるが、**こちらは影響が局所で閉じる。**

## Agentic RAG（ADK）との関係

- **完全にインデックス側（index-time）の話。** 検索側の変更は不要
- **エージェントの探索ループと衝突しない**（索引の質が上がるだけ）

## 反証・限界

1. **Anthropic はベンチマーク名を明示していない。** 「コードベース・小説・arXiv 論文」とあるだけで、
   **第三者が同一条件で追試できない**。数値の説得力はここで一段落ちる
2. **Jina は長文脈埋め込みモデルの販売元。** 「長文脈モデルを使え」という結論は自社に有利
3. **どちらが良いかを判定できるソースが無い**（指標が違い、同一条件の比較実験も無い）
4. **効果量の桁が違って見える**（−35% の失敗率削減 vs +1.9pt の nDCG）が、
   **指標が違うので「Contextual Retrieval のほうが強い」とは言えない**
5. **日本語での効果は、どちらも不明**
6. **文脈生成が誤った場合**（LLM が要約を間違える）の影響を、Anthropic は述べていない

## 未解決

- **Contextual Retrieval と Late Chunking を同一条件で比較した第三者のソース**が欲しい
- **Layout Parser の見出し階層を「文脈」として前置する**のは、
  LLM に書かせるのと比べてどうなのか（**誰も測っていない**。
  ⚠ この問いは Claude が立てたものであり、ソースにはない）
