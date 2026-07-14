---
title: "Create strong empirical evaluations（Anthropic 公式ドキュメント）"
type: doc
url: "https://platform.claude.com/docs/en/test-and-evaluate/develop-tests"
year: 2026
venue: Anthropic 公式ドキュメント
authors: [Anthropic]
tier: B+
status: done
skipped_reason: null
relevance: 4
goals: [3]
tags: [evaluation, eval-design, llm-grading, official-docs]
tech: [rag-evaluation]
read_date: 2026-07-14
---

# [Create strong empirical evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)

## TL;DR

**「量を質より優先せよ」**。少数の高品質な人手採点よりも、
**やや精度が落ちても自動採点できる問題を多く用意するほうが良い**、と公式に述べている。

## 主張（What）

> **"Prioritize volume over quality: More questions with slightly lower signal automated grading
> is better than fewer questions with high-quality human hand-graded evals."**
> （eval 設計原則の 3 番目として明記）

採点方法は 3 種類:

1. **自動採点** — 完全一致 / 文字列一致 / コードによる採点 / **LLM による採点**
2. **人手採点** — 「高品質だが少数」になりがちで、**上記のとおり優先度は下げられている**
3. **LLM による採点** — Likert 尺度・二値分類・順序尺度の例が豊富に示されている

> "Structure questions to allow for automated grading
> (e.g., multiple-choice, string match, code-graded, LLM-graded)."

## 結果・数値（Evidence）

**定量評価なし。** 具体的なテストケース数の推奨値も**示されていない**
（「何件用意せよ」という数字は公式ドキュメントには無い）。

## 信頼性評価（Assess）

- **tier の根拠**: **B+**（公式ドキュメント）。**「Anthropic はこう推奨している」という事実**の
  一次情報として最上位。ただし**「なぜそう言えるか」の実験的根拠は示されていない**
- **立場**: LLM（自社製品）による採点を推奨する立場である点は割り引く必要がある

## 達成条件との関係

- **条件 3（精度）**: **「人手で少数を丁寧に採点する」より「自動採点で数を稼ぐ」**という方針を、
  モデルベンダーが公式に推奨している。
  **営業への説明で「人手ベンチマークが唯一の正解ではない」根拠として使える**

## 疑問・未解決

- **推奨テストケース数の数字が無い。** 「量を優先」と言うが、下限は示されていない
  （その数字は [ares](ares.md) の 150 件、[buckley-voorhees-stability](buckley-voorhees-stability.md) の
  25〜50 クエリで補う必要がある）
