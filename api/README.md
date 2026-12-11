# meshi-diary API

Go で書いた API サーバー。仕様は [docs/api.md](../docs/api.md)、テーブル定義は [docs/table.md](../docs/table.md) を参照。

## 構成

```
api/
├── cmd/
│   ├── server/              エントリーポイント（設定の読み込み、DB・R2 の準備、HTTP サーバーの起動）
│   └── backfill-thumbnails/ サムネイルがまだない写真のサムネイルを作る（1回だけ手で実行する）
└── internal/
    ├── auth/            ログイン（ID トークンの検証、セッション Cookie、認証ミドルウェア）
    ├── config/          環境変数の読み込み
    ├── handler/         ルーティングと HTTP ハンドラー
    ├── httpx/           JSON のレスポンスと共通のエラーレスポンス
    └── infra/
        ├── postgres/    PostgreSQL（Neon）への接続と GORM のモデル
        └── r2/          Cloudflare R2（S3 互換 API）の操作
```

- ルーティングは標準の `net/http`（Go 1.22 以降の `"GET /health"` のような書き方）を使う
- DB のスキーマは [db/migrations](../db/migrations) の SQL が正。GORM の AutoMigrate は使わない

## セットアップ

必要なもの: Go 1.25 以降（依存ライブラリが要求するため。古い Go でも `GOTOOLCHAIN=auto` なら自動で取得される）

```sh
cd api
cp .env.example .env   # 値を入れる
make migrate-up        # db/migrations を DB に適用する
make run               # http://127.0.0.1:8080 で起動
curl -i http://127.0.0.1:8080/health
```

## make のコマンド

| コマンド | 内容 |
| --- | --- |
| `make run` | `.env` を読み込んでサーバーを起動する |
| `make build` | `bin/server` を作る |
| `make test` | テストを実行する（DB のテストはスキップされる） |
| `make test-db` | DB への書き込み・読み出しを確かめる。トランザクションをロールバックするのでデータは残らない。`TEST_DATABASE_URL` がなければ `DATABASE_URL` を使う |
| `make migrate-up` | マイグレーションを適用する |
| `make migrate-down` | マイグレーションを1つ戻す |
| `make backfill-thumbnails` | サムネイルがまだない（`thumbnail_key` が NULL の）写真のサムネイルを作る。`ARGS=-dry-run` を付けると、対象の枚数を数えるだけ |

マイグレーションは [golang-migrate](https://github.com/golang-migrate/migrate) を `go run` で実行するので、別にインストールしなくてよい。

## 環境変数

| 名前 | 必須 | 説明 |
| --- | --- | --- |
| `LISTEN_ADDR` | | 待ち受けるアドレス。手元で動かすときに使う。ないときは `PORT` を使い、それもなければ `127.0.0.1:8080` |
| `PORT` | | 待ち受けるポート（全アドレスで待ち受ける）。Cloud Run が渡すので、自分では設定しない |
| `DATABASE_URL` | ○ | Neon の接続文字列（`?sslmode=require` を付ける） |
| `R2_ACCOUNT_ID` | ○ | Cloudflare のアカウント ID |
| `R2_ACCESS_KEY_ID` | ○ | R2 の API トークンのアクセスキー ID |
| `R2_SECRET_ACCESS_KEY` | ○ | R2 の API トークンのシークレット |
| `R2_BUCKET` | ○ | 写真を保存するバケット名 |
| `GOOGLE_CLIENT_ID` | ○ | Google の OAuth クライアント ID。ID トークンの `aud` の検証に使う |
| `SESSION_SECRET` | ○ | セッション Cookie の署名に使う秘密鍵。32 バイト以上（`openssl rand -base64 32` で作る）。足りないと起動しない |
| `ALLOWED_EMAILS` | ○ | `/signup` できるメールアドレス（カンマ区切り） |
| `SESSION_COOKIE_PATH` | | セッション Cookie の Path。既定は `/`。本番は Vercel が中継するパスにそろえて `/meshi-diary-api/` にする（デプロイのワークフローで渡す） |

## デプロイ

API は Cloud Run（`asia-southeast1`。Neon の ap-southeast-1 と同じ地域）で動かす。

master に `api/` の変更が入ると、GitHub Actions（[.github/workflows/deploy-api.yml](../.github/workflows/deploy-api.yml)）が次を行う。

1. `go vet` と `go test` を実行する（失敗したらデプロイしない）
2. [Dockerfile](Dockerfile) でイメージを作り、Artifact Registry に送る
3. Cloud Run にデプロイする。秘密の値は Secret Manager から環境変数として渡す。新しいリビジョンが起動しなければ、前のリビジョンのまま失敗にする
4. `/health` が通ることを確かめる

GitHub の Actions のページから手動でも実行できる（`workflow_dispatch`）。Google Cloud へは Workload Identity 連携で認証するので、鍵は置かない。認証できるのは、このリポジトリの master で動くワークフローだけ。

| 項目 | 値 |
| --- | --- |
| サービス | `meshi-diary-api` |
| イメージの置き場所 | Artifact Registry の `meshi-diary`（新しい 5 つだけ残す） |
| 実行するサービスアカウント | `meshi-diary-api@<プロジェクト ID>.iam.gserviceaccount.com`（Secret を読むだけ） |
| デプロイするサービスアカウント | `meshi-diary-deploy@<プロジェクト ID>.iam.gserviceaccount.com`（GitHub Actions が使う） |
| インスタンス | 0〜2。メモリ 512 MiB・CPU 1。使わないときは 0 になり、次のリクエストで起きるのに数秒かかる |

マイグレーションは CI では行わないので、手元で `make migrate-up` を実行する。

### 前からある写真のサムネイルを作る（1回だけ）

サムネイルを作るようにする前（#103）に保存した写真は `thumbnail_key` が NULL で、カレンダーと一覧に元の写真を表示している。手元で、本番の DB と R2 を指す `.env` を使って実行する（`make migrate-up` と同じ）。

```sh
cd api
make backfill-thumbnails ARGS=-dry-run   # 対象の枚数を数える
make backfill-thumbnails                 # 古い写真から1枚ずつ作る。最後に created・skipped・failed の数が出る
make backfill-thumbnails ARGS=-dry-run   # 0 になっていればよい
```

- API を止めずに実行してよい。途中で止めても（Ctrl-C）、失敗した写真があっても、もう一度実行すれば残りを作る
- 失敗した写真は、ログの `photo failed` に `photo_id` と理由が出る。`thumbnail_key` は NULL のままなので、元の写真で表示される

### Google Cloud の初期設定（1回だけ）

`gcloud` にログインし、リポジトリの直下で bash で行う。api/.env には本番の値を入れておく。

```sh
PROJECT_ID=<プロジェクト ID>
REGION=asia-southeast1
REPO=ShunsukeNaka/meshi-diary
RUNTIME_SA="meshi-diary-api@$PROJECT_ID.iam.gserviceaccount.com"
DEPLOY_SA="meshi-diary-deploy@$PROJECT_ID.iam.gserviceaccount.com"
gcloud config set project "$PROJECT_ID"

# 1. 使う API を有効にする
gcloud services enable run.googleapis.com artifactregistry.googleapis.com \
  secretmanager.googleapis.com iamcredentials.googleapis.com

# 2. イメージの置き場所を作る。新しい 5 つを残し、それより古く 7 日たったものは消す
gcloud artifacts repositories create meshi-diary --repository-format=docker --location="$REGION"
cat > /tmp/cleanup-policy.json <<'JSON'
[
  {"name": "keep-recent", "action": {"type": "Keep"}, "mostRecentVersions": {"keepCount": 5}},
  {"name": "delete-old", "action": {"type": "Delete"}, "condition": {"tagState": "any", "olderThan": "7d"}}
]
JSON
gcloud artifacts repositories set-cleanup-policies meshi-diary --location="$REGION" --policy=/tmp/cleanup-policy.json

# 3. API を実行するサービスアカウントを作る
gcloud iam service-accounts create meshi-diary-api --display-name="meshi-diary API"

# 4. 本番の値の入った api/.env から Secret を作り、API を実行するサービスアカウントだけが読めるようにする
#    Secret の名前は環境変数の名前を小文字・ハイフンにして meshi-diary- を付けたもの（例: DATABASE_URL → meshi-diary-database-url）
(
  set -a; . api/.env; set +a
  for name in DATABASE_URL R2_ACCOUNT_ID R2_ACCESS_KEY_ID R2_SECRET_ACCESS_KEY R2_BUCKET \
    GOOGLE_CLIENT_ID SESSION_SECRET ALLOWED_EMAILS; do
    secret="meshi-diary-$(printf '%s' "$name" | tr 'A-Z_' 'a-z-')"
    printf '%s' "${!name}" | gcloud secrets create "$secret" --data-file=-
    gcloud secrets add-iam-policy-binding "$secret" \
      --member="serviceAccount:$RUNTIME_SA" --role=roles/secretmanager.secretAccessor
  done
)

# 5. サービスを作る。中身は Google のサンプルのイメージで、CI の最初のデプロイで API に置き換わる
#    API はログインを自分で確かめるので、だれでも呼べるようにする（--allow-unauthenticated）
gcloud run deploy meshi-diary-api --image=us-docker.pkg.dev/cloudrun/container/hello \
  --region="$REGION" --service-account="$RUNTIME_SA" --allow-unauthenticated

# 6. デプロイするサービスアカウントを作り、デプロイに要る権限だけを付ける
gcloud iam service-accounts create meshi-diary-deploy --display-name="meshi-diary deploy (GitHub Actions)"
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:$DEPLOY_SA" --role=roles/run.developer
gcloud artifacts repositories add-iam-policy-binding meshi-diary --location="$REGION" \
  --member="serviceAccount:$DEPLOY_SA" --role=roles/artifactregistry.writer
gcloud iam service-accounts add-iam-policy-binding "$RUNTIME_SA" \
  --member="serviceAccount:$DEPLOY_SA" --role=roles/iam.serviceAccountUser

# 7. GitHub Actions から鍵なしで認証できるようにする（このリポジトリの master のワークフローだけ）
gcloud iam workload-identity-pools create github --location=global
gcloud iam workload-identity-pools providers create-oidc meshi-diary \
  --location=global --workload-identity-pool=github \
  --issuer-uri=https://token.actions.githubusercontent.com \
  --attribute-mapping=google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.ref=assertion.ref \
  --attribute-condition="assertion.repository == '$REPO' && assertion.ref == 'refs/heads/master'"
POOL=$(gcloud iam workload-identity-pools describe github --location=global --format='value(name)')
gcloud iam service-accounts add-iam-policy-binding "$DEPLOY_SA" --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/$POOL/attribute.repository/$REPO"

# 8. GitHub の Secrets に入れる値を出す
echo "$PROJECT_ID"
gcloud iam workload-identity-pools providers describe meshi-diary \
  --location=global --workload-identity-pool=github --format='value(name)'
echo "$DEPLOY_SA"
```

### GitHub の Secrets

リポジトリの Settings > Secrets and variables > Actions に登録する。公開リポジトリで Actions のログは誰でも見られるので、プロジェクト ID も Secrets に入れて、ログで伏せる。

| 名前 | 内容 |
| --- | --- |
| `GCP_PROJECT_ID` | プロジェクト ID |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | 初期設定の 8 で出る `projects/<番号>/locations/global/workloadIdentityPools/github/providers/meshi-diary` |
| `GCP_DEPLOY_SERVICE_ACCOUNT` | `meshi-diary-deploy@<プロジェクト ID>.iam.gserviceaccount.com` |

登録したら、Actions のページで Deploy API を手で実行する（`workflow_dispatch`）。

### Vercel の設定

Vercel の Settings > Environment Variables の `API_BASE_URL` を Cloud Run の URL にして、デプロイし直す。URL は次で出る。末尾に `/meshi-diary-api` は付けない。

```sh
gcloud run services describe meshi-diary-api --region=asia-southeast1 --format='value(status.url)'
```

### 状態を見る・手で操作する

```sh
gcloud run services logs read meshi-diary-api --region=asia-southeast1   # ログ
gcloud run revisions list --service=meshi-diary-api --region=asia-southeast1

# Secret の値を変える。:latest はデプロイのときに読まれるので、変えたら Deploy API を手で実行する
printf '%s' '<新しい値>' | gcloud secrets versions add meshi-diary-session-secret --data-file=-

# 前のリビジョンに戻す
gcloud run services update-traffic meshi-diary-api --region=asia-southeast1 --to-revisions=<リビジョン>=100
```
