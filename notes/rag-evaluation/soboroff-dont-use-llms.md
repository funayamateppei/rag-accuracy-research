---
title: "Don't Use LLMs to Make Relevance Judgments"
type: paper
url: "https://arxiv.org/abs/2409.15133"
year: 2025
venue: Information Retrieval Research, Vol. 1, No. 1（SIGIR 2024 LLM4Eval ワークショップ基調講演を基にした論文）
authors: [Ian Soboroff (NIST)]
tier: A
status: done
skipped_reason: null
relevance: 5
goals: [3]
tags: [evaluation, relevance-judgment, llm-as-judge, trec, annotation-cost, criticism]
tech: [rag-evaluation]
read_date: 2026-07-14
---

# [Don't Use LLMs to Make Relevance Judgments](https://arxiv.org/abs/2409.15133)

**著者は NIST の Ian Soboroff — TREC を運営している当人。** LLM 判定に対する最も強い反対側。

## TL;DR

TREC 形式のテストコレクションの適合性判定（relevance judgments）を作るには、
**契約アノテーター 6 名が 2〜4 週間、訓練と監督つきで作業する**必要がある。
その高コストゆえに LLM で代行する研究が盛んだが、著者の結論は
**「TREC 形式の評価のための適合性判定を LLM で作るな」**。

## ★ここが営業説明の核になる数値

> **「TREC 形式のテストコレクションの適合性判定の作成には、訓練と監督のもとで
> 契約アノテーター 6 名が 2〜4 週間を要する」**

**これが「まともなベンチマークを作る」の実際の工数**である。世界標準の評価基盤を運営している
NIST 本人による記述であり、**1 人開発の工数見積もりの基準線として最も強い引用になる。**

## 手法・主張（How / What）

- SIGIR 2024 の **LLM4Eval ワークショップ**の基調講演を論文化したもの
- Thomas et al.（Microsoft）が LLM で TREC Deep Learning Track の判定を再現した研究に対する
  批判的検討を含む
- 結論は明快: **TREC 形式の評価に使う適合性判定を LLM に作らせるべきではない**

## 結果・数値（Evidence）

| 項目 | 値 | 出典中の位置 |
|---|---|---|
| **人手判定の工数** | **契約アノテーター 6 名 × 2〜4 週間**（訓練・監督つき） | アブストラクト |

（※ 本文の詳細な論証は arXiv 版アブストラクトからは取得できていない。
**主張の骨子と工数の数値のみを確認済み**）

## 信頼性評価（Assess）

- **tier の根拠**: **A**。査読誌（Information Retrieval Research）掲載、かつ著者は
  **TREC を運営する NIST の当事者**。適合性判定のコストについては**最も権威のある一次情報**
- **立場の偏り**: TREC 側の当事者であるため、**TREC 形式の評価を守る立場**からの主張である点は
  割り引いて読む必要がある。ただし「工数がこれだけかかる」という**事実の記述**は立場に依存しない
- **対立するソース**: [thomas-llm-relevance](thomas-llm-relevance.md)（Microsoft）が
  「LLM は人手と同等かそれ以上」と主張。**真っ向から対立している**

## 達成条件との関係

- **条件 3（精度）**: 「精度を測る」こと自体のコストを示す。**測定は無料ではない**
- **実務への含意**: 「ベンチマークが欲しい」＝「**6 人 × 2〜4 週間の人手作業を発注してくれ**」

## 疑問・未解決

- 「LLM を使うな」の対象は **TREC 形式の学術評価**である。
  **製品開発における回帰テストや相対比較にも同じ結論が及ぶのかは、この論文からは読み取れていない**
  （本文未取得）
