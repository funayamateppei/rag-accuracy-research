---
title: "Large Language Models can Accurately Predict Searcher Preferences"
type: preprint
url: "https://arxiv.org/abs/2309.10621"
year: 2023
venue: arXiv（後に SIGIR 2024 に採録）。著者は Microsoft（Bing）
authors: [Paul Thomas, Seth Spielman, Nick Craswell, Bhaskar Mitra]
tier: A-
status: done
skipped_reason: null
relevance: 5
goals: [3]
tags: [evaluation, relevance-judgment, llm-as-judge, annotation-cost, bing]
tech: [rag-evaluation]
read_date: 2026-07-14
---

# [Large Language Models can Accurately Predict Searcher Preferences](https://arxiv.org/abs/2309.10621)

**「LLM に適合性判定をやらせてよい」とする側の代表。** Bing の実運用に基づく。
[soboroff-dont-use-llms](soboroff-dont-use-llms.md) と**真っ向から対立する**。

## TL;DR

LLM に文書の適合性ラベルを付けさせると、**人間のラベラーと同等の精度**が出る。
それどころか **Bing では、研究対象としたどの人間ラベラー集団よりも LLM のほうが良かった**。
コストは**典型的なクラウドワーカーの約 1/20**。

## 手法（How）

- 検索者本人（searcher）の「好み」を正解（ゴールド）とし、それを
  ① 第三者のアノテーター ② クラウドワーカー ③ LLM がどれだけ当てられるかを比較する
- プロンプトを変えて LLM の判定精度を測る（TREC-Robust 等）

## 結果・数値（Evidence）

### LLM 判定と人間ラベルの一致（Cohen's κ）

| ラベラー | Cohen's κ | 出典 |
|---|---|---|
| **LLM（プロンプト依存）** | **0.20 〜 0.64** | 本論文（TREC-Robust） |
| **クラウドワーカー** | **0.24 〜 0.52** | Damessie et al. (2017) を本論文が引用 |
| **統制環境下の作業者（ラボ）** | **0.58** | 同上 |

> 原文: "The performance here (κ 0.20 to 0.62) compares favourably to that seen by
> Damessie et al. (2017), who re-judged 120 documents from TREC-Robust and saw κ of 0.24 to 0.52
> for crowd workers, and κ of 0.58 for workers in a controlled lab."

**＝ LLM の判定のブレは、人間のブレの範囲に収まっている。**
**ただしプロンプト次第で κ が 0.20 まで落ちる**ことに注意（プロンプト設計が支配的）。

### Bing での結果

> "LLMs perform better on this metric than any population of human labellers that we study."

### コスト（★営業説明に効く）

Table 5 の相対コスト（典型的なクラウドワーカーを ×1 とする）:

| ラベラー | 相対コスト |
|---|---|
| **LLM** | **×1/20** |
| 典型的なクラウドワーカー | ×1 |
| よく訓練されたクラウドワーカー | ×5 |
| 社員（human employees） | ×8 |

**＝ 人手判定を LLM に置き換えると、コストは約 1/20 になる。**

## 信頼性評価（Assess）

- **tier の根拠**: **A-**（arXiv プレプリント。後に SIGIR 2024 採録）。
  Bing の実運用データに基づく点は強い
- **実験設計の偏り**: **Microsoft は LLM 判定を製品評価に使いたい立場。**
  ただしコスト表・κ の範囲（0.20 という悪い値も含む）を開示しており、都合の良い数字だけではない
- **対立**: [soboroff-dont-use-llms](soboroff-dont-use-llms.md)（NIST / TREC 側）が
  **明確に反対**している。**この対立は未解決**

## 達成条件との関係

- **条件 3（精度）**: **人手の適合性判定を LLM で代替する最も強い根拠**。
  かつ**コスト 1/20** という具体的な数字が出せる

## 疑問・未解決

- **κ が 0.20〜0.64 と幅が大きい。** プロンプト設計で結果が大きく変わるということは、
  **「LLM 判定」と一口に言っても再現性が担保されない**ということでもある
- Soboroff の反論に対する再反論は本論文には無い（時系列が逆）
