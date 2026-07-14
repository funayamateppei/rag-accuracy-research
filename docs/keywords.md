# 検索ワード・技術名の見取り図

掘る入口になる語を並べたもの。**「この領域には何と何があるか」の地図であって、推薦リストではない。**
どれを読むかはリポジトリ所有者が決める。読むと決めた記事を投げてもらえれば `notes/` にまとめる。

- **最終更新**: 2026-07-14
- 各項目は「技術名 — 1 行説明 — 検索に使える語」の形。**数値は書かない**
  （効果量は記事を読んでから `notes/` に出典つきで書く）
- **前提**: PDF の解析・分割は **GCP Document AI Layout Parser** に任せる（自前でやらない）。
  検索側は **ADK による Agentic RAG**。よって「よりよい chunking / parsing 手法」の語は載せない

---

## A3-1. 文書内の階層を保持・活用する

| 技術名 | 何をするものか | 検索語 |
|---|---|---|
| **Parent-Child Chunking** | 小さい子チャンクで検索し、生成には親（節・章）を渡す | `parent document retriever`, `parent-child chunking` |
| **Auto-Merging Retrieval** | 同じ親の子チャンクが多数ヒットしたら親にまとめて昇格させる | `auto-merging retriever`, `hierarchical node parser` |
| **Small-to-Big Retrieval** | 検索単位と生成単位を分ける考え方の総称 | `small-to-big retrieval`, `decoupling chunks for retrieval and synthesis` |
| **Sentence Window Retrieval** | 文単位で検索し、前後 N 文を付けて返す | `sentence window retrieval` |
| **Document Hierarchy / Section Path** | 見出し階層（1 章 > 1.2 節）をチャンクに持たせる（Layout Parser の出力を捨てずに保存する） | `section path`, `heading hierarchy RAG`, `structure-aware indexing` |
| **Hierarchical Indices** | 要約層と原文層の 2 段構えで、要約層から原文層に降りる | `hierarchical index RAG`, `multi-level index` |

## A3-2. 複数文書をまたぐ組織化（ツリー / グラフ）

| 技術名 | 何をするものか | 検索語 |
|---|---|---|
| **RAPTOR** | チャンクを再帰的にクラスタリング + 要約してツリーを自動構築し、全層を検索対象にする | `RAPTOR recursive abstractive processing tree-organized retrieval` |
| **GraphRAG (Microsoft)** | LLM でエンティティ・関係を抽出しナレッジグラフ化、コミュニティ検出して階層要約 | `GraphRAG`, `community detection summarization`, `Leiden algorithm` |
| **LightRAG / nano-graphrag** | GraphRAG の軽量版。構築コストを下げた実装系 | `LightRAG`, `nano-graphrag` |
| **HippoRAG** | 海馬の索引理論に着想。知識グラフ + Personalized PageRank で multi-hop 検索 | `HippoRAG`, `personalized pagerank retrieval` |
| **Knowledge Graph RAG** | 手法の総称。実体・関係の三つ組で検索する | `knowledge graph RAG`, `triple extraction`, `entity linking` |
| **Document Summary Index** | 文書ごとの要約を索引にし、要約でヒットしたら本文チャンクを返す | `document summary index` |
| **Recursive Retrieval / Multi-Document Agents** | 文書ごとにサブインデックスを持ち、上位が振り分ける | `recursive retrieval`, `multi-document agent RAG` |

## A3-3. ベクトル索引そのもの（検索基盤）

| 技術名 | 何をするものか | 検索語 |
|---|---|---|
| **ANN（近似最近傍探索）** | 全件比較せずに近いベクトルを高速に探す手法の総称 | `approximate nearest neighbor`, `ANN search` |
| **HNSW** | グラフ型 ANN。pgvector / 主要ベクトル DB の標準 | `HNSW`, `hierarchical navigable small world`, `pgvector HNSW` |
| **IVFFlat** | クラスタに分割して探索範囲を絞る ANN | `IVFFlat`, `inverted file index` |
| **Recall / QPS トレードオフ** | ANN のパラメータ（`m`, `ef_search`, `probes`）と精度・速度の関係 | `ann-benchmarks`, `ef_search recall tradeoff` |
| **Hybrid Search** | ベクトル検索と全文検索（BM25）を組み合わせる | `hybrid search`, `BM25 + vector`, `reciprocal rank fusion (RRF)` |
| **Quantization** | ベクトルを圧縮してメモリと速度を稼ぐ | `scalar quantization`, `binary quantization`, `product quantization` |

## A4. メタデータ

| 技術名 | 何をするものか | 検索語 |
|---|---|---|
| **Metadata Filtering** | 属性でフィルタしてからベクトル検索する | `metadata filtering vector search`, `pre-filtering vs post-filtering` |
| **Self-Query Retriever** | 自然文クエリから LLM がフィルタ条件を生成する | `self-query retriever`, `query constructor` |
| **Auto Metadata Extraction** | LLM に要約・キーワード・見出しを自動生成させてメタデータにする | `metadata extractor LLM`, `title extractor`, `keyword extractor` |
| **Metadata in Embedding** | メタデータを本文に前置して一緒に埋め込む（フィルタではなく混入） | `metadata injection embedding`, `context prefix embedding` |

## A5. 埋め込み前のエンリッチ

| 技術名 | 何をするものか | 検索語 |
|---|---|---|
| **Contextual Retrieval** | 各チャンクに「文書全体の中での位置づけ」を LLM で数十トークン前置してから埋め込む（Anthropic 提唱） | `contextual retrieval anthropic`, `contextual embeddings`, `contextual BM25` |
| **Late Chunking** | 先に文書全体を長文脈埋め込みモデルに通し、トークン埋め込みを後からチャンク単位でプールする（Jina 提唱） | `late chunking`, `jina late chunking` |
| **Proposition / Dense X Retrieval** | 文を独立した命題（proposition）に分解して検索単位にする | `dense x retrieval`, `propositionizer`, `proposition-based retrieval` |
| **HyDE** | 仮想の回答文を生成してそれで検索する（※クエリ側なのでスコープ外寄り） | `HyDE hypothetical document embeddings` |
| **Summary-Augmented Chunk** | チャンクに要約やタイトルを付けて埋め込む | `summary augmented chunk`, `title prepending` |

## Agentic RAG（検索側の前提。索引側に何を要求するかを見るため）

検索側は **ADK（Google Agent Development Kit）で組んだエージェント**である前提。
エージェントが「どう探すか」は、索引側が「何をツールとして出せるか」と表裏なので、この列も掘る。

| 技術名 | 何をするものか | 検索語 |
|---|---|---|
| **Agentic RAG** | エージェントが検索ツールを自律的に複数回呼び、結果を見て次の検索を決める | `agentic RAG`, `agentic retrieval survey` |
| **Google ADK** | Google のエージェント開発フレームワーク。ツール定義・マルチエージェント | `google agent development kit`, `ADK tools`, `ADK RAG` |
| **Vertex AI RAG Engine / Search** | GCP のマネージド RAG。ADK から呼ぶツールになりうる | `vertex ai rag engine`, `vertex ai search grounding` |
| **ReAct** | 思考と行動（ツール呼び出し）を交互に回す古典的ループ | `ReAct reasoning acting` |
| **Self-RAG** | 検索するか否か・検索結果を使うか否かをモデル自身が判定する | `Self-RAG`, `reflection token retrieval` |
| **Corrective RAG (CRAG)** | 検索結果の質を評価し、悪ければ再検索・Web 検索に切り替える | `corrective RAG`, `CRAG retrieval evaluator` |
| **Adaptive RAG** | クエリの難易度で検索戦略（無検索 / 単発 / 多段）を切り替える | `adaptive RAG query complexity` |
| **Query Decomposition / Sub-question** | 複雑な質問を小問に割り、それぞれ検索する | `query decomposition RAG`, `sub-question query engine` |
| **Router / Tool Selection** | 複数の索引・ツールから適切なものをエージェントが選ぶ | `router retriever`, `tool selection RAG` |
| **Retrieval as Tools（索引の露出設計）** | 索引を「検索 / 目次一覧 / 節の展開 / 隣接取得」等の関数としてエージェントに渡す設計 | `retrieval tools for agents`, `tool design RAG`, `MCP retrieval server` |
| **Multi-hop / Iterative Retrieval** | 検索 → 読解 → 再検索を繰り返して多段の答えに到達する | `iterative retrieval`, `IRCoT`, `multi-hop retrieval` |

**この列を掘るときの論点**（判断はしない。両論あることを記録するための軸）:

- 索引に**構造を持たせる**（RAPTOR の要約ツリー等）のと、エージェントが**多段で掘る**のは、
  どちらも「階層をたどる」を実現しうる。**どちらに寄せるか**は文献で意見が割れる論点
- エージェントが探索する分、**クエリ時の LLM 呼び出し回数とレイテンシ**が増える
  （索引側に前もって作り込むとインジェスト時コストに移る）

---

## 精度の測り方（評価方法論）★調査済み

**→ 結果は [`synthesis/benchmark-cost.md`](../synthesis/benchmark-cost.md) と
[`tech/rag-evaluation.md`](../tech/rag-evaluation.md) にまとまっている（一次情報 7 本）。**
以下は、さらに掘る場合の入口。**未調査の節（5. オンライン評価）が残っている。**

### 1. 正解データをどう作るか（ここが一番高い）

| 用語 | 何の話か | 検索語 |
|---|---|---|
| **Cranfield パラダイム** | 「クエリ集合 + 正解（適合性判定）+ 指標」で検索を評価する古典的枠組み。**現代の検索評価はほぼこれの子孫** | `cranfield paradigm information retrieval`, `test collection` |
| **Relevance judgments / qrels** | 「このクエリにこの文書は適合するか」の人手ラベル。**これを作る作業が評価コストの本体** | `relevance judgments`, `qrels`, `TREC assessors` |
| **Pooling** | 全文書 × 全クエリは判定しきれないので、上位だけを人手判定する手法。**その手抜きが生む偏り**も議論がある | `TREC pooling`, `pool depth bias`, `incomplete judgments` |
| **Inter-annotator agreement** | 人によって「適合」の判断がズレる問題。**「何をもって正解とするか」が揺れる証拠** | `inter-annotator agreement`, `Cohen's kappa`, `assessor disagreement IR` |
| **Graded relevance** | 適合/不適合の 2 値ではなく段階評価。nDCG はこれを前提にする | `graded relevance`, `relevance scale` |

### 2. 何を指標にするか

| 用語 | 何を測るか | 検索語 |
|---|---|---|
| **Recall@k / Precision@k** | 上位 k 件に正解がどれだけ入ったか | `recall@k`, `precision@k retrieval` |
| **nDCG@k** | 順位を考慮した適合度。**検索の標準指標** | `nDCG`, `normalized discounted cumulative gain` |
| **MRR / MAP** | 最初の正解の順位 / 平均適合率 | `mean reciprocal rank`, `mean average precision` |
| **Faithfulness / Groundedness** | **生成された答えが、取ってきた文書に基づいているか**（幻覚していないか） | `faithfulness RAG`, `groundedness`, `attribution evaluation` |
| **Context Precision / Context Recall** | 検索した文脈が「必要十分だったか」。RAG 特有の指標 | `context precision recall RAGAS` |
| **Answer Correctness / Relevance** | 最終回答が正しいか・問いに答えているか | `answer correctness`, `answer relevance` |

### 3. 人手を減らす手段（と、その限界）

| 用語 | 何の話か | 検索語 |
|---|---|---|
| **LLM-as-a-judge** | 人手判定を LLM に代行させる。**評価コストを下げる本命だが、バイアスの議論がある** | `LLM-as-a-judge`, `G-Eval`, `judge agreement with human` |
| **判定バイアス** | LLM 判定の既知の偏り（位置バイアス、冗長な回答を好む、自己生成物を好む） | `position bias LLM judge`, `verbosity bias`, `self-preference bias` |
| **合成テストセット生成** | 文書から QA ペアを LLM に自動生成させる。**「実際のユーザーの問い方」とは分布が違う**という批判が要注意点 | `synthetic test set generation RAG`, `RAGAS testset generator`, `question generation from documents` |
| **評価フレームワーク** | 上記を実装したもの | `RAGAS`, `TruLens`, `DeepEval`, `ARES`, `promptfoo`, `Vertex AI Gen AI Evaluation Service`, `LangSmith evaluation` |

### 4. 「N が足りない」を裏づける語（★営業への説明に効く）

| 用語 | 何の話か | 検索語 |
|---|---|---|
| **サンプルサイズ設計** | 「何件のクエリを評価すれば、その差が偶然でないと言えるか」 | `sample size determination`, `margin of error proportion`, `statistical power analysis` |
| **信頼区間 / 有意差** | **少数のクエリで出た「+3pt」は誤差に埋もれる**という話 | `confidence interval retrieval evaluation`, `statistical significance IR`, `paired bootstrap test` |
| **クエリ数の必要量** | IR 評価に何トピック必要かという古典的議論 | `how many topics are enough IR`, `number of queries reliability`, `Voorhees TREC reliability` |
| **評価の再現性** | 同じ評価が別の集合で再現するか | `reproducibility information retrieval evaluation` |

### 5. オフラインを作らずに測る道（★1 人開発の現実解として掘る価値あり）

| 用語 | 何の話か | 検索語 |
|---|---|---|
| **トレースベース評価** | 実運用のログ（入力 → 出力 → 人手修正）を eval に変える。**まさに [openai-thrive-tax-agent](../notes/provenance-trace/openai-thrive-tax-agent.md) がやっていること** | `trace-based evaluation`, `production traces to evals`, `online evaluation LLM` |
| **暗黙のフィードバック** | クリック・修正・再検索といった利用者の行動を正解の代理として使う | `implicit feedback retrieval`, `click model`, `user correction as label` |
| **A/B テスト / インターリービング** | 2 つの検索方式をオンラインで直接比較する。**オフライン正解データが要らない** | `interleaving evaluation`, `online A/B testing search` |
| **回帰テストとしての eval** | 「精度の絶対値」ではなく「壊れていないこと」を測る発想 | `regression eval LLM`, `golden set regression test` |

---

## 評価ベンチマーク（数値の出どころとして頻出）

| 名前 | 何か | 検索語 |
|---|---|---|
| **BEIR** | 検索タスクのゼロショット評価ベンチ。多くの論文がここで比較する | `BEIR benchmark` |
| **MTEB** | 埋め込みモデルの総合リーダーボード | `MTEB leaderboard` |
| **NQ / HotpotQA / QuALITY / NarrativeQA** | RAG 論文が使う QA データセット（HotpotQA は multi-hop、QuALITY は長文） | `HotpotQA multi-hop`, `QuALITY benchmark` |
| **nDCG@k / Recall@k / MRR** | 検索精度の指標。効果量は必ずこの単位で語られる | `nDCG`, `recall@k retrieval metric` |

## 用語（記事を読むときに引っかかる語）

- **Multi-hop QA** — 複数文書をまたいで初めて答えが出る質問。ツリー / グラフ手法が強みを主張する土俵
- **Lost in the Middle** — 長いコンテキストの中央にある情報が使われにくい現象
- **Chunk Size / Overlap** — 効果量が chunk size に強く依存するため、比較時に必ず確認すべき条件
- **Ingestion / Index-time vs Query-time** — コストがどちら側に乗るかの区別
- **Incremental Indexing** — 文書 1 件追加で索引全体を作り直さずに済むか（ツリー / グラフ手法の弱点になりやすい）

---

## LLM-Wiki（★調査済み → [`tech/llm-wiki.md`](../tech/llm-wiki.md)）

「LLMWiki」の正体は **Karpathy の LLM-wiki パターン**だった。**ソース 3 本を読了済み。**

| 技術名 | 何をするものか | 検索語 |
|---|---|---|
| **LLM-Wiki** | LLM が相互リンクされた Markdown の wiki を逐次構築・保守し、index から辿って読む | `karpathy llm wiki`, `agent-maintained knowledge base` |
| **Open Knowledge Format (OKF)** | 上記を仕様化した Google Cloud のオープン形式（YAML frontmatter + Markdown） | `open knowledge format`, `OKF bundle`, `knowledge-catalog` |
| **Agent Skills / SKILL.md** | 知識をファイルに外出しし、必要時のみ読む（progressive disclosure） | `agentskills.io`, `SKILL.md`, `progressive disclosure agent` |
| **qmd** | Karpathy が「wiki が大きくなったら使え」と挙げた Markdown 用ローカル検索（BM25 + ベクトル + LLM リランク、MCP 対応） | `qmd markdown search`, `tobi/qmd` |
| **Memex** | このパターンの思想的祖先（Vannevar Bush, 1945） | `memex vannevar bush`, `associative trails` |

**まだ裏が取れていない語**（3 ソースとも定量評価が無いため、精度の証拠を別系統から探す必要がある）:

- `automatic knowledge base construction (AKBC)`
- `entity-centric knowledge organization`
- `LLM-generated summary index vs vector retrieval`（**index 方式 vs ベクトル検索の精度比較**）
