---
title: "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems"
type: paper
url: "https://arxiv.org/abs/2311.09476"
year: 2024
venue: NAACL 2024
authors: [Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia]
tier: A
status: done
skipped_reason: null
relevance: 5
goals: [3]
tags: [evaluation, ares, ppi, prediction-powered-inference, llm-judge, sample-size]
tech: [rag-evaluation]
read_date: 2026-07-14
---

# [ARES: An Automated Evaluation Framework for RAG Systems](https://arxiv.org/abs/2311.09476)

**「人手アノテーションを最小限にして、統計的に妥当な評価を行う」枠組み。**
**必要な人手アノテーション数の具体的な数字（150 件）を出している唯一のソース。**

## TL;DR

合成データで LLM 判定器を fine-tune し、**少量の人手アノテーションで判定器のバイアスを補正する**
（PPI = prediction-powered inference）。**必要な人手アノテーションは 150 件以上。**
**100〜150 件を下回ると、システム間の差を意味のある形で区別できなくなる。**

## 手法（How）

1. **合成データ生成** — コーパスの文書から、LLM に質問・回答を生成させる
   （強い negative / 弱い negative も作る）
2. **LLM 判定器の fine-tune** — 上記の合成データで軽量な判定モデルを学習
3. **PPI による補正** — **少量の人手アノテーション（human preference validation set）**を使って、
   判定器の誤りを統計的に補正し、**信頼区間つきの推定値**を出す

**＝「LLM 判定は誤る」ことを前提に、その誤りを人手の小さな検証セットで補正する設計。**

## 結果・数値（Evidence）

### ★必要な人手アノテーション数（最重要）

| 項目 | 値 | 原文 |
|---|---|---|
| **必要な人手アノテーション** | **150 件以上** | "a human preference validation set of 150 annotated datapoints or more" |
| **下限** | **100〜150 件を下回ると、システム間の区別ができなくなる** | "below about 100-150 datapoints in the human preference validation set, ARES cannot meaningfully distinguish between the alternate RAG systems" |
| 実験で実際に使った数 | **300 件**（PPI 用、Table 1） | — |

### 「150 件」とは具体的に何か

- **1 件 = 「クエリ・取得パッセージ・回答」の 3 つ組に、人間が判定ラベルを付けたもの。**
  判定内容は 3 指標（context relevance / answer faithfulness / answer relevance）についての正否。
  **＝ LLM 審判にやらせるのと同じ判定を、人間が 150 件だけ行う**
- **用途は「審判の学習」ではない。** 審判モデルは**合成データで fine-tune** される
  （FLAN-T5 XXL に文書からクエリ・回答・強弱の negative を生成させる）。
  原文: "we use our synthetic dataset to fine-tune several lightweight LLMs"
- **人手 150 件は、その審判が**どれだけ誤るか**を測り、統計的に補正するために使う**（PPI）。
  原文: "PPI utilizes a small set of human annotated datapoints for computing its confidence intervals"
- **これがあると「システム A は B より良い、誤差はこの範囲」と信頼区間つきで言える。**
  無ければ「LLM がそう言った」で終わる

```
合成データ（人手ゼロ）  →  LLM 審判を fine-tune
人手ラベル 150 件以上   →  審判の誤りを推定し補正 → 信頼区間つきの結論
```

> ⚠ **論文は「150 件が 3 指標の合計なのか、指標ごとなのか」を明示していない。**
> 指標ごとなら実質 450 件以上になる。**この点は未確定。**

[buckley-voorhees-stability](buckley-voorhees-stability.md) の「クエリ 25〜50 件」とは**別の軸**
（あちらは評価クエリの数、こちらは**判定器を補正するためのラベル数**）。**両方必要。**

### RAGAS との比較

| 指標 | ARES と RAGAS の差 |
|---|---|
| **Context Relevance の正解率** | **ARES が RAGAS より 59.9 ポイント高い** |
| **Answer Relevance の正解率** | **ARES が RAGAS より 14.4 ポイント高い** |
| ランキング相関（Kendall's τ） | Context Relevance で +0.065、Answer Relevance で +0.132 |

**＝ [ragas](ragas.md) の弱点（特に Context Relevance）を、他者が定量的に指摘している。**

## 信頼性評価（Assess）

- **tier の根拠**: **A**。NAACL 2024 の査読論文。著者は Stanford / Databricks（Matei Zaharia ら）
- **実験設計の偏り**: 自フレームワーク（ARES）が RAGAS に勝つ実験である点は割り引く必要がある。
  ただし**「150 件必要」という数字は自分のツールの制約を認める方向の記述**であり、
  誇張のインセンティブが無い
- **triangulation**: RAGAS の Context Relevance が弱いという指摘は、
  RAGAS 自身の論文（一致 0.70）とも整合する。**2 ソースで一致**

## 達成条件との関係

- **条件 3（精度）**: **「人手ゼロでは統計的に妥当な評価はできない。だが 150 件で足りる」**
  という中間解を示す。**1 人開発の現実解として最も具体的**

## 疑問・未解決

- **150 件は「判定器の補正」に必要な数**であって、
  **評価クエリ集合の必要数とは別**。両方要る点に注意
- ドメイン（日本語・建設業）での再現性は不明
