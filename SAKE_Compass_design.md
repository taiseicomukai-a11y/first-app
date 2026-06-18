# SAKE Compass 設計書

## 1. システムアーキテクチャ

SAKE Compass は、日本酒初心者が専門用語を知らなくても味を探索できる「日本酒版 Spotify」を目指す。中心価値は、従来の甘口/辛口ではなく、消費者が直感的に理解できる味覚言語へ変換する点にある。

```mermaid
flowchart LR
  A["レビュー/官能評価テキスト"] --> B["前処理"]
  B --> C["Sentence-BERT Embedding"]
  C --> D["UMAP 2D Projection"]
  C --> E["HDBSCAN Clustering"]
  E --> F["LLM Cluster Naming"]
  F --> G["Feature Scoring"]
  G --> H["PostgreSQL + pgvector"]
  H --> I["FastAPI"]
  I --> J["Next.js / Mobile-first UI"]
  J --> K["検索・診断・味覚マップ・説明可能AI"]
```

## 2. ER 図

```mermaid
erDiagram
  sake ||--o{ review : has
  sake ||--|| flavor_feature : has
  sake ||--o{ sake_cluster : belongs_to
  cluster ||--o{ sake_cluster : contains
  sake ||--o{ favorite : saved_as
  user ||--o{ favorite : owns
  sake ||--o{ drinking_history : recorded_as
  user ||--o{ drinking_history : owns

  sake {
    uuid id PK
    text name
    text brewery
    text prefecture
    numeric alcohol
    integer polishing_ratio
    vector embedding
    numeric map_x
    numeric map_y
  }

  review {
    uuid id PK
    uuid sake_id FK
    text text
    text source
    vector embedding
  }

  cluster {
    uuid id PK
    text cluster_name
    text consumer_label
    text description
  }

  sake_cluster {
    uuid sake_id FK
    uuid cluster_id FK
    numeric confidence
  }

  flavor_feature {
    uuid sake_id PK
    integer beginner_friendly
    integer juice_feeling
    integer wine_feeling
    integer meal_pairing
    integer aroma_impact
    integer reward_feeling
    integer sake_identity
    integer repeat_desire
  }
```

## 3. API 設計

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/sakes` | 銘柄一覧。`q`, `feature`, `cluster` で絞り込み |
| GET | `/api/sakes/{id}` | 銘柄詳細、特徴、説明、類似銘柄を返す |
| POST | `/api/search/by-features` | 選択特徴から嗜好ベクトルを作成し類似銘柄を返す |
| POST | `/api/diagnosis` | 質問回答から嗜好ベクトルを生成しおすすめを返す |
| GET | `/api/map` | UMAP 座標、クラスタ、代表タグを返す |
| POST | `/api/reviews` | 将来拡張: レビュー投稿 |
| POST | `/api/sommelier/chat` | 将来拡張: AI ソムリエチャット |

## 4. ディレクトリ構成

```text
sake-compass/
  apps/
    web/
      app/
      components/
      lib/
      styles/
    api/
      app/
        main.py
        routers/
        services/
        schemas/
  packages/
    ai/
      embedding.py
      clustering.py
      labeling.py
      explain.py
    db/
      migrations/
      schema.sql
      seed.sql
  docs/
    research.md
    api.md
```

## 5. DB スキーマ

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE sake (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name text NOT NULL,
  brewery text NOT NULL,
  prefecture text NOT NULL,
  alcohol numeric(4,1),
  polishing_ratio integer,
  embedding vector(384),
  map_x numeric(8,4),
  map_y numeric(8,4)
);

CREATE TABLE review (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  sake_id uuid NOT NULL REFERENCES sake(id) ON DELETE CASCADE,
  text text NOT NULL,
  source text,
  embedding vector(384)
);

CREATE TABLE cluster (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  cluster_name text NOT NULL,
  consumer_label text NOT NULL,
  description text NOT NULL
);

CREATE TABLE sake_cluster (
  sake_id uuid REFERENCES sake(id) ON DELETE CASCADE,
  cluster_id uuid REFERENCES cluster(id) ON DELETE CASCADE,
  confidence numeric(4,3) NOT NULL DEFAULT 0.8,
  PRIMARY KEY (sake_id, cluster_id)
);

CREATE TABLE flavor_feature (
  sake_id uuid PRIMARY KEY REFERENCES sake(id) ON DELETE CASCADE,
  beginner_friendly integer CHECK (beginner_friendly BETWEEN 0 AND 100),
  juice_feeling integer CHECK (juice_feeling BETWEEN 0 AND 100),
  wine_feeling integer CHECK (wine_feeling BETWEEN 0 AND 100),
  meal_pairing integer CHECK (meal_pairing BETWEEN 0 AND 100),
  aroma_impact integer CHECK (aroma_impact BETWEEN 0 AND 100),
  reward_feeling integer CHECK (reward_feeling BETWEEN 0 AND 100),
  sake_identity integer CHECK (sake_identity BETWEEN 0 AND 100),
  repeat_desire integer CHECK (repeat_desire BETWEEN 0 AND 100)
);

CREATE INDEX sake_embedding_idx ON sake USING ivfflat (embedding vector_cosine_ops);
CREATE INDEX review_embedding_idx ON review USING ivfflat (embedding vector_cosine_ops);
```

## 5.1 dataset2.csv の利用

今回提供された `dataset2.csv` は 713 銘柄で、主な列は以下の通り。

| Column | 用途 |
|---|---|
| `id` | 銘柄ID |
| `name` | 銘柄名 |
| `breweryId` | 蔵元ID |
| `breweryname` | 蔵元名 |
| `areaId` | 都道府県IDとして利用 |
| `f1`〜`f6` | 既存特徴ベクトル |
| `tagIds` | `flavor-tags.json` と結合し、根拠となる味覚表現として利用 |

プロトタイプでは `f1`〜`f6` を以下の8軸に変換している。

- 初心者飲みやすさ
- ジュース感
- ワイン感
- 食中酒適性
- 香りインパクト
- ご褒美感
- 日本酒らしさ
- リピートしたさ

`tagIds` は `flavor-tags.json` の対応表で自然言語タグに変換している。これにより Explainable AI 欄では、単なるタグIDではなく「酸味」「辛口」「フルーティ」「リンゴ」「華やか」などの根拠表現として表示できる。

## 6. AI 設計

1. レビュー、蔵元コメント、官能評価メモを収集する。
2. 表記揺れ、ノイズ、販売文句、重複文を除去する。
3. Sentence-BERT でテキストを embedding 化する。
4. UMAP で 2D 座標へ圧縮し、味覚マップに利用する。
5. HDBSCAN で自然な味覚クラスタを抽出する。
6. GPT にクラスタ内の代表語、代表レビュー、銘柄例を渡し、初心者向けラベルを生成する。
7. 各クラスタを「初心者飲みやすさ」「ジュース感」「ワイン感」「食中酒適性」「香りインパクト」「ご褒美感」「日本酒らしさ」「リピートしたさ」へ変換する。
8. 詳細画面では、レビュー根拠、クラスタ共通語、近傍銘柄を根拠として説明する。

## 7. UI モック方針

- スマホファースト。
- 白背景、広めの余白、藍色アクセント。
- ダークモード対応。
- トップ画面は検索、特徴選択、診断、味覚マップへすぐ入れる。
- 詳細画面は、初心者向け説明、消費者理解軸レーダー、味の例え、根拠説明、類似銘柄を一画面で把握できる構成。

## 8. 研究テーマ化

研究タイトル案:

**甘口・辛口を置き換える新しい日本酒味覚言語の開発: LLM と官能表現クラスタリングによる初心者向け Explainable Recommendation**

評価方法:

- 従来指標と新指標の理解しやすさ比較。
- 初心者の銘柄選択満足度。
- クラスタ名の妥当性評価。
- レコメンド理由説明の納得度。
- レーダーチャート軸の再現性、安定性。
