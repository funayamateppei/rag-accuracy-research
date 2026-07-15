---
title: "JMTEB / JQaRA（日本語の検索・埋め込みベンチマーク）"
type: doc
url: "https://github.com/sbintuitions/JMTEB"
year: 2026
venue: GitHub（SB Intuitions / hotchpotch）
authors: [SB Intuitions, Yuichi Tateno (hotchpotch)]
tier: B+
status: done
skipped_reason: null
relevance: 5
goals: [3]
tags: [japanese, benchmark, jmteb, jqara, ndcg, evaluation]
tech: [japanese-eval]
read_date: 2026-07-14
---

# JMTEB / JQaRA — 日本語の検索ベンチマーク

- **JMTEB**: https://github.com/sbintuitions/JMTEB
- **JQaRA**: https://github.com/hotchpotch/JQaRA

**このリポジトリで集めた数値は、すべて英語ベンチマークのもの。**
**日本語で同じ効果が出る保証はどこにもない。** そのことを確認するための土台。

## TL;DR

**日本語にも検索評価の土台はある。**
**JMTEB** は日本語の埋め込みモデル総合ベンチ（**28 データセット、うち検索が 11**）。
**JQaRA** は**日本語 RAG の検索・リランキング評価**に特化（**テスト 1,667 問 × 各 100 パッセージ**）。
**JQaRA の結果では、リランカーが密ベクトル検索を大きく上回っている**（nDCG@10 で 0.77 vs 0.63）。

## JMTEB（Japanese Massive Text Embedding Benchmark）

- **管理**: SB Intuitions
- **規模**: **28 データセット**、5 タスク
  - Classification 7 / Clustering 3 / STS 2 / **Retrieval 11** / Reranking 5
- **検索データセット**: JaqketRetrieval、MrTidyRetrieval（Mr. TyDi 日本語）、JaGovFaqsRetrieval、
  NLPJournal 系 4 種、JaCWIRRetrieval、MIRACLRetrieval、MintakaRetrieval、MultiLongDocRetrieval
- **リーダーボードは MTEB Leaderboard に統合されている**

**＝ MTEB（英語中心の総合リーダーボード）の日本語版。**

## JQaRA（Japanese Question Answering with Retrieval Augmentation）

- **目的**: 「**LLM が RAG を用いた際に回答精度が上がるような情報を、検索によって取得できるか**」を測る
- **構築**: JAQKET（クイズ）の問題 + **Wikipedia を 400 文字以内にチャンク化**
- **規模**: **テスト 1,667 問 × 各 100 パッセージ** / dev 1,737 問 × 50 / 適合ラベル 16,726 件
- **ラベル付け**: ルールベース + ローカル LLM（7B/13B）+ GPT-3.5/GPT-4 の相互検証 + **人手レビュー**
- **主要指標**: **nDCG@10**（副次: MRR@10）

### 掲載されている結果（nDCG@10）

| モデル | nDCG@10 | 種別 |
|---|---|---|
| **ruri-reranker-large** | **0.7712** | **リランカー** |
| japanese-reranker-cross-encoder-large-v1 | 0.71 | リランカー |
| **ruri-large** | **0.6287** | **密ベクトル検索** |
| GLuCoSE-base-ja-v2 | 0.606 | 密ベクトル検索 |

**★リランカーが密ベクトル検索を大きく上回っている**（0.77 vs 0.63）。

## 信頼性評価（Assess）

- **tier の根拠**: **B+**（公式リポジトリ）。**「日本語ベンチマークが何であるか」の一次情報**
- **限界**:
  - **どちらも Wikipedia / クイズ / 公的 FAQ が中心。**
    **建設業の社内 PDF（表・図・専門用語・社内固有名詞）とは分布が違う**
  - **JQaRA のラベル付けに LLM が関与している**（GPT-3.5/GPT-4 の相互検証）。
    **LLM 判定のバイアスが正解データ側に入っている可能性がある**
    （[`tech/rag-evaluation.md`](../../tech/rag-evaluation.md) の論点と接続）

## 達成条件との関係

- **条件 3（精度）**: **日本語で測る土台は存在する。**
  **ただし本リポジトリが集めた手法（RAPTOR / Contextual Retrieval / 親子チャンク / proposition）を
  日本語ベンチで検証したソースは、まだ 1 つも見つけていない**

## ★このノートの本質的な意味

**「英語の数値をそのまま信じてよいか」への答えは、現時点で「分からない」。**

- **RAPTOR の +20.3pt も、Contextual Retrieval の −35% も、Dense X の +10.1pt も、すべて英語**
- **日本語で追試したソースを、本リポジトリはまだ 1 本も持っていない**
- **JQaRA の結果は、少なくとも「リランキングは日本語でも効く」ことを示している**
  （ただしこれは B 系＝今回のスコープ外）

## 疑問・未解決

- **本リポジトリで集めた手法を、日本語ベンチで測ったソースはあるか**（未調査）
- **JQaRA / JMTEB の分布（Wikipedia・クイズ）は、業務文書とどれくらい違うのか**
- **日本語特有の問題**（表記揺れ、送り仮名、専門用語の分かち書き）は、
  チャンク粒度や BM25 の効き方に影響するはず。**未調査**
