---
title: "Open Knowledge Format (OKF) のご紹介"
type: doc
url: "https://cloud.google.com/blog/ja/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing/"
year: 2026
venue: Google Cloud Blog（Data Cloud）
authors: [Sam McVeety, Amir Hormati]
tier: B+
status: done
skipped_reason: null
relevance: 5
goals: [1, 2, 3]
tags: [okf, llm-wiki, knowledge-graph, markdown-frontmatter, metadata, agent-grounding, google-cloud]
tech: [markdown-knowledge-bundle]
read_date: 2026-07-14
---

# [Open Knowledge Format (OKF) のご紹介](https://cloud.google.com/blog/ja/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing/)

英語原文: 2026-06-13 公開 / 日本語版: 2026-06-22。**v0.1**。
仕様とリファレンス実装: https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf

## TL;DR

**知識を「YAML frontmatter + Markdown 本文」のファイル群（bundle）として表現する、
ベンダー非依存のオープン仕様。** Karpathy の **LLM-wiki パターンを形式仕様化したもの**と
記事は明言している。**ファイルパスが概念 ID** になり、**Markdown リンクがそのままグラフの辺**になる。
必須フィールドは `type` **1 つだけ**で、それ以外は producer が自由に決める。**定量評価は一切ない。**

> ユーザーが言っていた「LLMWiki」は、この LLM-wiki パターンのこと。OKF はその標準化版。

## 第1パス評価（5C）

- **Category**: 仕様（オープンフォーマットの提案）＋リファレンス実装の公開。手法論文ではない
- **Context**: Karpathy の LLM-wiki を出発点に、メタデータカタログ / セマンティックレイヤ /
  ナレッジグラフの「ベンダーごとに SDK もスキーマも違う」問題への回答として位置づけられている
- **Correctness**: 前提（組織の知識が wiki・カタログ・コードコメント・人の頭に散らばっている）は妥当。
  ただし**「この形式にすると検索精度が上がる」という主張も証拠も無い**。あくまで**可搬性・相互運用性**の話
- **Contributions**: ① OKF v0.1 仕様（1 ページに収まる） ② BigQuery を走査して OKF 文書を
  自動生成する Enrichment Agent ③ bundle をグラフ可視化する静的 HTML ④ サンプル bundle 3 種
- **Clarity**: 明快。スキーマ例・ディレクトリ例あり

---

## 手法（How）

### bundle のディレクトリ構造

**概念（concept）1 つ = Markdown ファイル 1 つ。ファイルパスが概念 ID。**

```
sales/
├── index.md
├── datasets/
│   ├── index.md
│   └── orders_db.md
├── tables/
│   ├── index.md
│   ├── orders.md
│   └── customers.md
└── metrics/
    ├── index.md
    └── weekly_active_users.md
```

- `index.md` — 階層ナビゲーション（任意）
- `log.md` — タイムスタンプ付きの変更履歴（任意）
- **ディレクトリ構造が親子関係を、Markdown リンクがそれを超えたグラフを表す**

### 概念ファイルのスキーマ

```yaml
---
type: BigQuery Table          # ★必須はこれだけ
title: Orders
description: One row per completed customer order.
resource: https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders
tags: [sales, revenue]
timestamp: 2026-05-28T14:30:00Z
---

# Schema
| Column | Type | Description |
|--------|------|-------------|
| `order_id` | STRING | Globally unique order identifier. |
| `customer_id` | STRING | FK to [customers](/tables/customers.md). |

# Joins
Joined with [customers](/tables/customers.md) on `customer_id`.
```

**制約は極小**: 必須は `type` のみ。許される type の種類・追加フィールド・本文の節構成は
**すべて producer 定義**。仕様が定めるのは「相互運用の接面」であって「内容モデル」ではない、と明言。

### 設計原則（記事の主張）

1. **制約を最小に** — `type` だけ必須
2. **producer と consumer の分離** — 人が書いた bundle を AI が読む / 自動生成した bundle を人が見る、
   のどちらも成立する。LLM を差し替えても bundle はそのまま
3. **プラットフォームではなくフォーマット** — SDK もアカウントも不要。クラウド・DB・
   モデルプロバイダ・エージェントフレームワークに依存しない

### リファレンス実装（Google が同時公開）

- **Enrichment Agent** — BigQuery のデータセットを走査し、テーブル / ビューの OKF 概念文書を起草。
  **2 回目の LLM パス**で引用・スキーマ・結合パスを付けて肥やす
- **静的 HTML ビジュアライザ** — bundle をグラフとして可視化。単一ファイル・バックエンド不要
- **サンプル bundle 3 種** — GA4 e-commerce / Stack Overflow / Bitcoin の公開データセット

いずれも **proof-of-concept と明記**されている。

## 結果・数値（Evidence）

**定量評価なし。** ベンチマークも精度も採用実績の数値も、v0.1 の発表時点では提示されていない。
記事に出てくる「数値らしきもの」は以下だけ。

| 項目 | 値 |
|---|---|
| 仕様のバージョン | v0.1 |
| 仕様の分量 | **1 ページに収まる**（適合基準・リンク規則・予約ファイル名） |
| 必須フィールド数 | **1**（`type`） |
| サンプル bundle | 3 種 |

Karpathy の引用として「LLM は退屈せず、相互参照の更新を忘れず、1 パスで 15 ファイルを触れる」
という主張が載っているが、**これは定量評価ではない。**

## 信頼性評価（Assess）

- **tier の根拠**: B+。**フォーマット仕様そのものを定義している一次情報**なので、
  「OKF がどういう形式か」については最上位のソース。GitHub に仕様と実装が公開されており検証可能
- **実験設計の偏り**: Google Cloud の製品（Knowledge Catalog）が OKF bundle を取り込むように
  更新されており、**自社製品への導線がある**。ただし「オープン仕様であり Google 製品外での採用も歓迎」
  と明言し、実際に GitHub で公開している。**精度の主張をしていないので、
  「自社ベンチで勝った」型の汚染は無い**（そもそも測っていない）
- **同じ論点に触れている別ソース**: ADK Skills（`notes/adk-skills.md`）が同じ
  「Markdown + YAML frontmatter を知識単位にし、エージェントに読ませる」路線。
  **両者とも「ベクトル検索ではなく、LLM がファイルを選んで読む」方式**である点が一致している

## 達成条件との関係

- **条件 1（誰でも使える）**: 検索側の話ではない。ただし人間が GitHub 上でそのまま読める形式であり、
  「AI が読む知識」と「人が読むドキュメント」を分けなくて済む
- **条件 2（登録者ゼロ分類）**: **要注意。** OKF 自体は「人が Markdown を書く」ことを妨げないので、
  素朴に使えば**人手分類が前提**になる（＝条件 2 に反する）。
  **ただし Enrichment Agent は「BigQuery を走査して OKF 文書を LLM に自動生成させる」**ものであり、
  **producer を自動化すれば条件 2 を満たしうる**。
  この「知識の構造化を LLM に自動でやらせる」部分が、我々の関心にとっての本丸
- **条件 3（精度）**: **定量評価なし。** OKF は「検索精度を上げる」とは一言も主張していない。
  主張しているのは**可搬性・相互運用性・ベンダーロックイン回避**
- **更新・削除**: **ファイル単位。1 概念の追加・更新・削除はそのファイルだけで完結する。**
  ベクトル索引を持たないので再インデックス不要。`log.md` に変更履歴を残す規約がある。
  **リンク（グラフの辺）の整合性は誰が保つのかは仕様に書かれていない**（Karpathy の引用は
  「LLM が相互参照を更新できる」と言っているが、保証ではない）

## Agentic RAG（ADK）との関係

- **どちら側の話か**: **両方にまたがる。** インデックス側の「知識をどう貯めるか」の形式でありつつ、
  consumer は「エージェントが bundle を読む」ことを想定している。
  **ベクトル索引ではなく、ファイル階層 + リンクをエージェントに辿らせる**設計
- **ツールとしての露出**: 記事は明示していないが、bundle は
  「ファイルシステムにマウントできる / 任意の検索ツールでインデックスできる / tarball で配れる」
  と書かれており、`index.md` を読む → リンクを辿る、という**ナビゲーション型ツール**として渡せる形
- **クエリ時の LLM 呼び出し**: リンクを辿るたびに往復が増える（回数の記載なし）

## 疑問・未解決

- **これはベクトル検索の代替なのか、併用するものなのか。** 記事は「任意の検索ツールで
  インデックスできる」と書くだけで、**OKF bundle × ベクトル検索の関係は定義していない**
- **スケール限界が不明。** 概念が数万個になったとき、エージェントが index.md とリンクを辿る方式は
  成立するのか。**この点は ADK Skills の `list_skills` と同じ疑問**（一覧方式の破綻点はどこか）
- **Enrichment Agent の生成精度が測られていない。** 「LLM が OKF 文書を自動生成する」ことが
  条件 2 の鍵になるのに、その精度・失敗モードのデータが無い
- OKF の対象は主に**構造化データ資産（BigQuery テーブル・メトリクス）**であり、
  **PDF のような非構造文書を OKF 概念に落とす方法は示されていない**
