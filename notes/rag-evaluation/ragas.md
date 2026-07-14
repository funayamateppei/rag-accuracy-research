---
title: "RAGAS: Automated Evaluation of Retrieval Augmented Generation"
type: paper
url: "https://arxiv.org/abs/2309.15217"
year: 2024
venue: EACL 2024（System Demonstrations）
authors: [Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert]
tier: A
status: done
skipped_reason: null
relevance: 5
goals: [3]
tags: [evaluation, ragas, faithfulness, answer-relevance, context-relevance, reference-free]
tech: [rag-evaluation]
read_date: 2026-07-14
---

# [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217)

**「正解データを作らずに RAG を評価する」枠組み。** 1 人開発にとって最も現実的な選択肢の 1 つ。

## TL;DR

**人手の正解回答（ground truth）を必要としない reference-free 評価。**
LLM に「回答を主張（statement）に分解させ、文脈で裏づけられるか検証させる」ことで
**Faithfulness / Answer Relevance / Context Relevance** の 3 指標を自動算出する。
人間の判断との一致は **Faithfulness 0.95 と高いが、Context Relevance は 0.70 と低い。**

## 手法（How）

| 指標 | 計算方法 | 何を測るか |
|---|---|---|
| **Faithfulness** | 回答を LLM で**主張（statements）に分解** → 各主張が文脈で裏づけられるか検証 → **F = \|V\| / \|S\|**（V = 裏づけられた主張数、S = 全主張数） | **幻覚していないか**（回答が取得文脈に忠実か） |
| **Answer Relevance** | 回答から LLM に**質問を n 個逆生成** → 元の質問との**コサイン類似度の平均**（AR = (1/n)Σ sim(q, qᵢ)） | 回答が問いに答えているか |
| **Context Relevance** | 文脈から「回答に必要な文」だけを LLM に抽出させる → **CR = 抽出された文数 / 文脈の全文数** | **取ってきた文脈に無駄が無いか**（冗長性を罰する） |

**いずれも人手の正解回答を必要としない**（＝ reference-free）。

## 結果・数値（Evidence）

### 人間の判断との一致（WikiEval）

**評価データ**: WikiEval — **2022 年以降の出来事に関する Wikipedia 50 ページ**から
質問・文脈・回答の三つ組を作り、人間が注釈をつけたもの。

| 指標 | 人間との一致（正解率） |
|---|---|
| **Faithfulness** | **0.95** |
| **Answer Relevance** | **0.78** |
| **Context Relevance** | **0.70** |

**アノテーター同士の一致率**: Faithfulness / Context Relevance で **約 95%**、
Answer Relevance で **約 90%**。

### ★ここが重要

**Context Relevance の一致が 0.70 と最も低い。**
これは**検索側（どの文脈を取ってきたか）の評価が最も当てにならない**ことを意味する。
**我々の関心（A3〜A5 ＝ 検索側の設計）にとって、これは都合の悪い数字である。**

## 信頼性評価（Assess）

- **tier の根拠**: **A**。EACL 2024 のシステムデモ論文（査読あり）
- **実験設計の偏り**: 著者らは RAGAS（OSS ツール）の開発元。**自ツールが良いことを示す実験**である。
  検証データ（WikiEval, 50 ページ）は**小規模**で、ドメインも Wikipedia に限られる
- **対立するソース**: [ares](ares.md) が **「RAGAS の Context Relevance 判定は
  ARES より 59.9 ポイント低い」**と報告している。**RAGAS の弱点は他者からも指摘されている**

## 達成条件との関係

- **条件 3（精度）**: **人手の正解データ無しで動く**ため、1 人開発でも回せる。
  ただし**検索側の評価（Context Relevance）の信頼性が最も低い**という限界つき

## 疑問・未解決

- **WikiEval は 50 ページと小さい。** 日本語・建設業・社内 PDF で同じ一致率が出る保証はゼロ
- **Context Relevance = 抽出文数 / 全文数** という定義は「無駄の少なさ」であり、
  **「必要な文書を取りこぼしていないか（recall）」を測っていない**。
  **取りこぼしの評価には別途正解データが要る**
