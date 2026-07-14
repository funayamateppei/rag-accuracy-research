---
title: "RAG の精度評価（測り方そのもの）"
type: tech
genre: null
goals: [3]
sources: [soboroff-dont-use-llms, buckley-voorhees-stability, mt-bench-llm-judge, thomas-llm-relevance, ragas, ares, anthropic-eval-docs]
tags: [evaluation, relevance-judgment, llm-as-judge, sample-size, annotation-cost]
updated: 2026-07-14
---

# RAG の精度評価（測り方そのもの）

ソース: [`notes/rag-evaluation/`](../notes/rag-evaluation/)

| ノート | tier | 立場 |
|---|---|---|
| [soboroff-dont-use-llms](../notes/rag-evaluation/soboroff-dont-use-llms.md) | A | **LLM 判定に反対**（NIST / TREC 当事者） |
| [thomas-llm-relevance](../notes/rag-evaluation/thomas-llm-relevance.md) | A- | **LLM 判定を支持**（Microsoft / Bing） |
| [mt-bench-llm-judge](../notes/rag-evaluation/mt-bench-llm-judge.md) | A | LLM 判定を支持（バイアスも自ら定量化） |
| [buckley-voorhees-stability](../notes/rag-evaluation/buckley-voorhees-stability.md) | A | 必要クエリ数の古典 |
| [ragas](../notes/rag-evaluation/ragas.md) | A | 正解データ不要の自動評価 |
| [ares](../notes/rag-evaluation/ares.md) | A | 少量の人手 + 統計補正 |
| [anthropic-eval-docs](../notes/rag-evaluation/anthropic-eval-docs.md) | B+ | 量 > 質（公式推奨） |

## 一言定義

「RAG の精度が良い」を**測定可能な命題に変換する**ための方法論。
**何を正解とするか・誰が正解を決めるか・何件測るか**の 3 つを決めないと、精度は測れない。

## 解く問題

**「精度が良い」は、そのままでは検証も反証もできない。**
測るには最低限これが要る。

```mermaid
flowchart TD
    A["「RAG の精度が良い」"] --> B{"どの精度か"}
    B -->|検索側| C["正しい文書を引けたか<br/>recall@k / nDCG@k"]
    B -->|生成側| D["回答が文脈に忠実か<br/>faithfulness / groundedness"]
    C --> E["クエリ集合が要る"]
    C --> F["「この文書は適合」の<br/>人手ラベル（qrels）が要る"]
    D --> G["回答と文脈の対応判定が要る"]
    E --> H{"何件必要か"}
    F --> I{"誰が判定するか"}
    G --> I
    H --> J["クエリ 25〜50 件<br/>（Buckley & Voorhees 2000）"]
    I --> K["人手 / LLM / 併用"]
```

## 証拠テーブル

**数値はすべて一次情報から。**

| ソース | tier | 主張 | 効果量（何と比較して） | 前提条件 |
|---|---|---|---|---|
| soboroff-dont-use-llms | A | **人手判定は高コスト** | **TREC 形式の適合性判定 = 契約アノテーター 6 名 × 2〜4 週間**（訓練・監督つき） | TREC 形式の学術評価 |
| soboroff-dont-use-llms | A | LLM を適合性判定に使うな | 定量評価は未確認（本文未取得） | 同上 |
| buckley-voorhees-stability | A | 必要クエリ数 | **最低 25 件、50 件あればより良い** | TREC コレクション、2000 年 |
| buckley-voorhees-stability | A | 指標で信頼性が違う | **P@30 の平均誤差率は Average Precision の約 2 倍** | 同上 |
| mt-bench-llm-judge | A | LLM 審判は人間並み | **GPT-4 vs 人間の一致 85%** > **人間同士の一致 81%**（引き分け除く、80 問・約 3,000 票） | **回答品質の判定**であって適合性判定ではない |
| mt-bench-llm-judge | A | ただしバイアスがある | **位置を入れ替えると 65.0% しか一貫しない**（35% は順序で判定が変わる）。**自己選好: GPT-4 は自分を +10%、Claude-v1 は +25% 優遇** | 同上 |
| thomas-llm-relevance | A- | LLM の適合性判定は人手並み | **LLM の κ = 0.20〜0.64** vs **クラウドワーカー κ = 0.24〜0.52**、ラボ環境 κ = 0.58 | TREC-Robust。**プロンプト依存で κ が 0.20 まで落ちる** |
| thomas-llm-relevance | A- | コストが桁違いに安い | **LLM は典型的クラウドワーカーの約 1/20**（社員は ×8、訓練済みクラウドは ×5） | Bing の実運用 |
| ragas | A | 正解データ無しで評価できる | 人間との一致: **Faithfulness 0.95 / Answer Relevance 0.78 / Context Relevance 0.70** | WikiEval（**Wikipedia 50 ページ**のみ） |
| ares | A | 少量の人手で統計的に妥当な評価ができる | **LLM の採点を人間が答え合わせするのが 150 件以上必要。100〜150 件を下回るとシステム間の差を区別できない** | PPI による補正が前提 |
| ares | A | RAGAS より正確 | **Context Relevance で +59.9 ポイント**、Answer Relevance で +14.4 ポイント | 自フレームワークが勝つ実験である点は割引 |
| anthropic-eval-docs | B+ | 量 > 質 | 「**やや精度が落ちても自動採点で数を増やすほうが、少数の人手採点より良い**」。**具体的な件数の推奨は無し** | 公式推奨。実験的根拠は示されていない |

## コスト

| 方式 | 人手コスト | 出典 |
|---|---|---|
| **TREC 形式の本格ベンチマーク** | **アノテーター 6 名 × 2〜4 週間** | soboroff |
| **人手（社員）による判定** | クラウドワーカーの **8 倍** | thomas |
| **クラウドワーカー** | ×1（基準） | thomas |
| **LLM 判定** | **×1/20** | thomas |
| **ARES（LLM 採点 + 人間の答え合わせ）** | **人間が答え合わせするのは 150 件以上のみ** | ares |
| **RAGAS（reference-free）** | **人手ゼロ** | ragas |

## 反証・限界

1. **中心的な対立が未解決。**
   **Soboroff（NIST / TREC 当事者・tier A）は「LLM に適合性判定をさせるな」と明言**し、
   **Thomas ら（Microsoft・tier A-）は「人間より良い」と主張**する。**真っ向から対立している。**
   - **対立の条件仮説**: 用途が違う可能性がある。
     Soboroff が守っているのは**学術ベンチマーク（システム間の絶対比較・長期の再現性）**。
     Thomas が測っているのは**製品開発における実用的な判定**。
     **「学術的に通る評価」と「開発の意思決定に足る評価」は別物**かもしれない。
     **この仮説は未検証。**
2. **RAG の検索側の自動評価が一番弱い。**
   RAGAS の Context Relevance は人間との一致が **0.70** と 3 指標中最低で、
   ARES はそれを **59.9 ポイント低い**と指摘している。
   **我々の関心（A3〜A5 = 検索側の設計）は、最も自動評価しにくい領域である。**
3. **LLM 判定はプロンプトで結果が変わる**（κ が 0.20〜0.64 で振れる）。
   **「LLM に評価させた」だけでは再現性が無い。**

   ### 「プロンプトで変わるなら信用できない」という論点の整理

   - **人間も条件で変わる。** 同じ論文の比較で、クラウドワーカー **κ = 0.24〜0.52**、
     **訓練・統制された作業者で κ = 0.58**。
     **Soboroff の「訓練と監督つきで 6 名 × 2〜4 週間」は、まさに人間のばらつきを
     抑え込むためのコスト**である。人手が高いのは、この統制に金がかかるから
   - **ただし LLM 固有の厄介さがある**: プロンプトを固定すれば判定は再現するが、
     **「どのプロンプトが正しいか」を選ぶ基準が無い。基準を作るには人手の正解が要る**。
     **ここが循環している**（＝「LLM 判定は無料で正しい」は成り立たない）
   - **この循環を断つのが ARES の「人間による答え合わせ 150 件」**。プロンプトの良し悪しに関わらず、
     **その審判が実際にどれだけ外すかを実測してから使う**。
     **つまり κ の振れ幅は「LLM 判定をやめろ」ではなく「較正なしで使うな」という帰結にもなりうる**
   - **⚠ この整理は Claude の解釈であり、どのソースもこの形では述べていない。**
     Soboroff は「使うな」と言っており、**この整理と結論が一致しない**
4. **位置バイアスは無視できない**（GPT-4 でも順序入れ替えで 35% 判定が変わる）。
   対策（swap して 2 回評価）を入れるとコストは 2 倍になる。
5. **RAGAS の検証は Wikipedia 50 ページのみ。**
   日本語・建設業・社内 PDF で同じ数字が出る保証はゼロ。
6. **どのソースも「日本語」「業務ドメイン」での再現性を示していない。**

## 未解決

- **Soboroff vs Thomas の対立を解く条件が特定できていない**（上記の仮説は未検証）
- 「クエリ 25〜50 件」（Buckley & Voorhees, 2000）が、**LLM を使う RAG の評価にも当てはまるか**は
  どのソースも述べていない
- **オンライン評価（インターリービング / A-B テスト）の効率**については、
  一次情報を取得できていない（**未調査**。`docs/keywords.md` の該当節を参照）
