---
title: "Developer's Guide to Building ADK Agents with Skills"
type: blog
url: "https://developers.googleblog.com/developers-guide-to-building-adk-agents-with-skills/"
year: 2026
venue: Google Developers Blog
authors: [Lavi Nigam, Shubham Saboo]
tier: B+
status: done
skipped_reason: null
relevance: 4
goals: [1, 3]
tags: [adk, agent-skills, progressive-disclosure, context-management, agentskills-io]
tech: [agent-skills]
read_date: 2026-07-14
---

# [Developer's Guide to Building ADK Agents with Skills](https://developers.googleblog.com/developers-guide-to-building-adk-agents-with-skills/)

## TL;DR

ADK の **SkillToolset**（2026-04-01 公開）は、エージェントの知識を「SKILL.md」というファイル群に
外出しし、**必要なときだけ読み込む（progressive disclosure）**仕組み。起動時は各スキルの
**名前と説明（約 100 トークン）だけ**を積み、本体（5,000 トークン未満）は明示的に呼ばれたときに読む。
**これはベクトル検索ではなく、LLM 自身が「どのファイルを読むか」を選ぶ方式**である。

## 第1パス評価（5C）

- **Category**: 実装ガイド（フレームワーク機能の紹介）。手法提案でも比較実験でもない
- **Context**: agentskills.io の仕様に準拠。Anthropic の Claude Skills と同じ系譜で、
  Gemini CLI / Claude Code / Cursor など「40+ の製品」が同フォーマットを採用しているとする
- **Correctness**: 「システムプロンプトに全部盛るとトークンを食う」という前提は妥当。
  ただし**精度に関する定量評価は一切ない**（トークン削減率のみ）
- **Contributions**: ① progressive disclosure の 3 層モデル ② SkillToolset が自動生成する 3 ツール
  ③ スキルの 4 パターン（インライン / ファイル / 外部 / スキル生成スキル）
- **Clarity**: 具体的。ディレクトリ構造とコード例あり

---

## 手法（How）

### progressive disclosure の 3 層

| 層 | 中身 | いつ読まれるか | サイズ |
|---|---|---|---|
| **L1 Metadata** | スキル名 + 説明 | **起動時に全スキル分**を積む | 記事いわく**スキル 1 個あたり約 100 トークン** |
| **L2 Instructions** | SKILL.md 本体 | そのスキルが**明示的に呼ばれたとき** | 記事いわく**5,000 トークン未満**に収める |
| **L3 Resources** | 参照ファイル（style-guide.md 等） | **必要になったときだけ** | 制限の記載なし |

### SkillToolset が自動生成する 3 つのツール

- `list_skills` — L1 のメタデータを返す
- `load_skill` — L2 の本体を読む
- `load_skill_resource` — L3 の参照ファイルを読む

**エージェントはこの 3 ツールを叩いて、自分で読むものを決める。**
つまり「検索」ではなく「一覧 → 選択 → 読み込み」という**ナビゲーション型のアクセス**。

### ディレクトリ構造（ファイルベースのスキル）

```
skills/blog-writer/
├── SKILL.md           # L2: YAML frontmatter + Markdown 本文
└── references/
    └── style-guide.md # L3: 必要時のみ読む
```

`load_skill_from_dir` は SKILL.md が自作か外部からの取得かを区別しない
（agentskills.io が「universal directory format」を定めているため）。

### スキルの 4 パターン

1. **インライン** — Python の `models.Skill` オブジェクトとしてコード内に定義
2. **ファイルベース** — 上記ディレクトリ構造
3. **外部** — コミュニティのリポジトリ（awesome-claude-skills 等）から取得。API は 2 と同じ
4. **スキル・ファクトリ（メタスキル）** — エージェントが**実行時に新しい SKILL.md を生成する**。
   `skill-creator` というインラインスキルが、agentskills.io の仕様と実例を L3 リソースとして
   埋め込んでおり、それを参照して新スキルを書かせる

### agentskills.io 仕様の制約（記事に明記されているもの）

- 名前は **kebab-case、最大 64 文字**
- 説明は **1024 文字未満**
- **SKILL.md は 500 行未満**に保つ
- 詳細なドメイン知識は参照ファイル（L3）に逃がす

## 結果・数値（Evidence）

**精度に関する定量評価なし。** 記事が出している数値は以下のみ。

| 指標 | 値 | 何と比較して |
|---|---|---|
| ベースラインのコンテキスト使用量 | **約 90% 削減** | **スキル 10 個**を全部システムプロンプトに連結した場合 vs L1 だけ積む場合 |
| L1 のサイズ | スキル 1 個あたり約 100 トークン | — |
| L2 の推奨上限 | 5,000 トークン未満 | — |

- ベンチマーク名なし、検索精度（recall / nDCG）の測定なし
- 「10 個以上のタスクにスケールすると、指示の連結が毎回の LLM 呼び出しで数千トークンを食う」
  という主張が動機だが、**これによって回答精度がどう変わるかは測っていない**

## 信頼性評価（Assess）

- **tier の根拠**: B+ 相当。Google 公式ブログで、**ADK という API の挙動・制約
  （L1/L2/L3、3 つの自動生成ツール、仕様の文字数制限）を正確に述べている**点で公式ドキュメントに近い。
  ただし「なぜこれが良いか」の根拠は薄く、その部分は B（ベンダーブログ）として扱うべき
- **実験設計の偏り**: 自社フレームワーク（ADK）の機能紹介。90% 削減という数値は
  **自明な算術**（全部積む vs メタデータだけ積む）であり、第三者検証を要する類のものではないが、
  **精度への影響は測られていない**ことに注意
- **同じ論点に触れている別ソース**: Open Knowledge Format（`notes/okf-open-knowledge-format.md`）が
  同じ「Markdown + YAML frontmatter を知識の単位にし、エージェントに読ませる」路線。
  Anthropic の Claude Skills も同系（未読）

## 達成条件との関係

- **条件 1（誰でも使える）**: 検索側の話。エージェントが自分でスキルを選ぶので、
  利用者側の操作は増えない
- **条件 2（登録者ゼロ分類）**: **パターン 1〜3 は違反寄り** — SKILL.md は**人が書く**もので、
  ディレクトリ構造も人が切る。**ただしパターン 4（スキル・ファクトリ）は「エージェントが
  実行時に SKILL.md を自動生成する」**ため、自動化の余地がある。
  記事は「最終的な SKILL.md は human-in-the-loop でレビューすることを推奨」とも書いている
- **条件 3（精度）**: **定量評価なし。** トークン削減の話であって精度の話ではない
- **更新・削除**: ファイル単位なので、1 スキルの追加・削除は**そのファイルだけ**で完結する
  （再インデックス不要。ベクトル索引を持たないため）

## Agentic RAG（ADK）との関係

- **どちら側の話か**: **エージェントの探索ループ側**。索引にベクトルを持たず、
  「一覧を引く → 説明を読んで選ぶ → 本体を読む → 必要なら参照を読む」という**多段のファイル読み**
- **ツールとしての露出**: `list_skills` / `load_skill` / `load_skill_resource` の 3 つ。
  **この「一覧 → 展開」という形は、文書階層をエージェントに渡すときのツール設計にそのまま流用できる形**
- **クエリ時の LLM 呼び出し**: 層を降りるたびに 1 往復増える（L1 → L2 → L3 で最大 3 往復）

## 疑問・未解決

- **これは PDF などの文書検索には直接使えるのか。** スキルは「手順書・ドメイン知識」であって、
  大量の非構造文書ではない。**数万チャンク規模で `list_skills` 相当の一覧を LLM に読ませるのは
  破綻するはず**だが、その境界（何個までなら一覧方式が成立するか）は記事に書かれていない
- 「ベクトル検索なしで、LLM がファイル名と説明を見て選ぶ」方式の**精度**は、
  ベクトル検索と比べてどうなのか（この記事は比較していない）
