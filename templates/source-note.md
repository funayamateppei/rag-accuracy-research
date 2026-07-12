---
title: ""                 # 正式タイトル
type: paper               # paper | preprint | blog | doc | talk
url: ""                   # 一次情報の URL
year: 2026
venue: null               # 会議名 / 媒体名 / 発行組織。不明なら null
authors: []               # 筆頭 +α で十分。組織ブログなら組織名
tier: A-                  # A | A- | B+ | B | C  ← docs/00-research-design.md §3 に従い機械的に付与
status: todo              # todo | pass1 | pass2 | done | rejected
rejected_reason: null     # rejected の時のみ: constraint-violation | no-evidence | out-of-scope | superseded
relevance: 3              # 1-5。自プロジェクトへの関連度（第1パス時点の暫定でよい）
rq: []                    # 関係する RQ。例: [RQ2, RQ5]
tags: []                  # kebab-case。例: [tree-index, summarization]
tech: []                  # 対応する tech/ ノートのスラッグ（作成後に埋める）
read_date: null
---

# [タイトル](URL)

## TL;DR

（3 行以内。この手法は何で、何がどれだけ良くなったか）

## 第1パス評価（5C）

- **Category**: （何の提案か: 手法 / 実装ガイド / 比較実験 / サーベイ）
- **Context**: （どの技術系譜に属し、何を引用しているか → shared citations は search-log へ）
- **Correctness**: （前提は自分のユースケースに照らして妥当そうか）
- **Contributions**: （主要な貢献 1〜3 個）
- **Clarity**: （読む価値のある書き方か）
- **判定**: 精読する / ここで捨てる（理由）

> ここで捨てる場合、以下の節は書かず `status: rejected` で終了する。

---

以下、精読（第2パス）に進んだ場合のみ記入。

## 手法（How）

（客観。仕組み・アルゴリズム・データモデル。図があれば `assets/` へ）

## 結果・数値（Evidence）

（客観。ベンチマーク名 / ベースライン / 効果量 / アブレーション / レイテンシ・コスト。
数値は必ず「**何と比較して**」を併記。数値がない場合は「**定量評価なし**」と明記する）

## 信頼性評価（Assess）

- **tier の根拠**:
- **Purpose 汚染**: （自社製品が勝つ実験設計になっていないか / 再現手段はあるか）
- **裏を取るべき別ソース**: （triangulation の相手）

## 自プロジェクトへの適用（Reflect）★主観

- **制約適合**: 登録者ゼロ分類で成立するか → Yes / No / 条件付き
- **実装可能性**: pgvector + Prisma + Layout Parser 前提で実装できるか。`document_chunks` への影響
- **更新・削除**: 文書 1 件の追加 / 削除時に何が再計算になるか（RQ5）
- **matrix に入れる主張**:
  - 「（論点）について（主張）、証拠の強さ（強 / 中 / 弱）」の形で列挙

## 疑問・未解決

（著者に聞きたいこと、自分で実験しないと分からないこと → ギャップ候補）
