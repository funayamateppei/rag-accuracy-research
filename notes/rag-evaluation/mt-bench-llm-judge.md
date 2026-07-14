---
title: "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"
type: paper
url: "https://arxiv.org/abs/2306.05685"
year: 2023
venue: NeurIPS 2023 (Datasets and Benchmarks)
authors: [Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al.]
tier: A
status: done
skipped_reason: null
relevance: 5
goals: [3]
tags: [evaluation, llm-as-judge, position-bias, verbosity-bias, self-enhancement-bias]
tech: [rag-evaluation]
read_date: 2026-07-14
---

# [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)

**LLM-as-a-judge を「使ってよい」とする側の代表的根拠。** 同時に**バイアスも自分で定量化**している。

## TL;DR

GPT-4 を審判にした場合、**人間の専門家との一致率は 85%**。これは**人間同士の一致率 81% を上回る**。
ただし**位置バイアス・冗長性バイアス・自己選好バイアス**を著者自身が定量的に示しており、
**そのまま無防備に使えるわけではない**。

## 手法（How）

- **MT-bench**: 8 カテゴリ（writing / reasoning / math / coding / knowledge / roleplay 等）の
  **80 問のマルチターン質問**
- **58 名の専門家レベルのラベラー**による**約 3,000 票**を正解とする
- GPT-4 等を審判として、その判定が人間の判定とどれだけ一致するかを測る

## 結果・数値（Evidence）

### 一致率（★LLM 判定を正当化する数字）

| 比較 | 一致率 | 条件 |
|---|---|---|
| **GPT-4 審判 vs 人間** | **85%** | setup S2、**引き分けを除く** |
| **人間 vs 人間** | **81%** | 同上 |

> 原文: "The agreement under setup S2 (w/o tie) between GPT-4 and humans reaches 85%,
> which is even higher than the agreement among humans (81%)"

**つまり「LLM 審判は、人間同士のばらつきと同程度以内に収まっている」。**

### バイアス（★LLM 判定の限界を示す数字）

| バイアス | 定量値 |
|---|---|
| **位置バイアス** | 2 つの回答の**提示順を入れ替えたとき、GPT-4 が同じ判定を保つのは 65.0%**（＝ 35% は順序で判定が変わる）。60% を超えたのは GPT-4 のみ |
| **自己選好バイアス** | **GPT-4 は自分の回答を 10% 高い勝率で優遇**、**Claude-v1 は 25% 高い勝率で自分を優遇** |
| **冗長性バイアス** | 「繰り返しリスト」攻撃に対する失敗率: Claude **91.3%**、GPT-3.5 **91.3%**、GPT-4 **8.7%** |

### 規模

80 問 / 約 3,000 票の専門家投票 / 30,000 会話を公開。

## 信頼性評価（Assess）

- **tier の根拠**: **A**。NeurIPS 2023（Datasets & Benchmarks トラック）の査読論文
- **実験設計の偏り**: 著者らは LMSYS（Chatbot Arena 運営）。**LLM 審判を推進する立場**だが、
  **バイアスを自分で定量化して公開している**点は誠実。データも公開されており検証可能
- **重要な限界**: **これは「回答の良し悪し」の判定であり、「文書の適合性判定（relevance judgment）」
  ではない。** RAG の検索側（recall@k / nDCG）の評価に直接使えるかは、この論文は述べていない
- **対立するソース**: [soboroff-dont-use-llms](soboroff-dont-use-llms.md) が
  「適合性判定に LLM を使うな」と主張。ただし**対象が違う**（回答品質 vs 適合性判定）ため、
  **正面衝突ではない可能性がある**

## 達成条件との関係

- **条件 3（精度）**: **人手評価を LLM で代替する根拠として最も引用される数字（85% vs 81%）。**
  ただし位置バイアス（65% しか一貫しない）を知った上で、
  **順序を入れ替えて 2 回評価する等の対策込みで使う必要がある**

## 疑問・未解決

- **検索の適合性判定に転用できるか**は本論文の対象外
- 位置バイアス対策（swap して 2 回評価する）を入れた場合の**コストは 2 倍**になるが、
  その費用対効果は論じられていない
