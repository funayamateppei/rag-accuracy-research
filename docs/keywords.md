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

## 補足: 「LLMWiki」について

`LLMWiki` は検索してもこの分野で確立した技術名としては出てこない可能性が高い。
狙いが「**LLM に文書群を自動で Wiki 化させ、そのリンク構造・階層を検索に使う**」であれば、
近い語は以下。

- `Wiki-style knowledge base generation LLM`
- `automatic knowledge base construction (AKBC)`
- `entity-centric knowledge organization`
- **GraphRAG のコミュニティ要約** — 実質「自動生成された Wiki の目次」に近い構造を作る
- **RAPTOR の要約ツリー** — 同上（階層目次を自動生成する）

正確な出典を持っているなら、記事を投げてもらえれば `notes/` にまとめる。
