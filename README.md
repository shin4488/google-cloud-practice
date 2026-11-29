# google-cloud-practice

Google Cloud の Cloud Run・Workflows・Cloud Storage・BigQuery を試すためのリポジトリです。main ブランチへの push をきっかけに、GitHub Actions が Cloud Run へのデプロイと、SQL ファイルの Cloud Storage へのアップロードを行います。

## 構成

| パス | 内容 |
| --- | --- |
| `src/functions/<サービス名>/` | Cloud Run で動かす Python の HTTP 関数（[Functions Framework](https://github.com/GoogleCloudPlatform/functions-framework-python)）。ディレクトリ名が Cloud Run のサービス名になります |
| `src/queries/` | BigQuery で実行する SQL |
| `src/workflows/` | Workflows の定義。Cloud Storage から SQL を読み込み、BigQuery で実行します |
| `infra/` | Terraform。手順は [infra/README.md](infra/README.md) にあります |
| `.devcontainer/` | 開発用の Dev Container（gcloud CLI、Docker CLI、ruff、sqlfluff など） |
| `.github/workflows/` | デプロイとアップロード、PR の検査を行う GitHub Actions |

## デプロイの流れ

```mermaid
flowchart LR
    Push["main への push"]
    subgraph GHA["GitHub Actions"]
        Deploy["deploy-gc-cloudrun.yml"]
        Upload["upload-gcs.yml"]
    end
    subgraph GC["Google Cloud"]
        AR["Artifact Registry<br>cloud-run-source-deploy"]
        Run["Cloud Run"]
        GCS["Cloud Storage<br>queries/"]
    end
    Push -->|"src/functions/ の変更"| Deploy
    Push -->|"src/queries/ の SQL の変更"| Upload
    Deploy -->|"イメージを push（タグはコミットの SHA）"| AR
    AR -->|"gcloud run deploy"| Run
    Upload -->|"gcloud storage cp / rm"| GCS
```

| ワークフロー | 実行される条件 | 処理 |
| --- | --- | --- |
| [deploy-gc-cloudrun.yml](.github/workflows/deploy-gc-cloudrun.yml) | main への push で `src/functions/` 以下が変わったとき、または手動実行（`workflow_dispatch`）したとき | ディレクトリに Dockerfile があるサービスのうち、push で変更があったもの（手動実行ではすべて）ごとに、その Dockerfile でイメージをビルドして Artifact Registry に push し、同じ名前の Cloud Run サービスにデプロイします。Dockerfile がないサービス（worker-service）と、push で削除されたサービスはデプロイしません。手動実行で main 以外のブランチやタグを選んだときは、何もデプロイしません |
| [upload-gcs.yml](.github/workflows/upload-gcs.yml) | main への push で `src/queries/` 以下の `.sql` が変わったとき | 追加・変更した SQL をアップロードし、削除した SQL はバケットからも削除します。名前を変えた SQL は、新しい名前でアップロードして古い名前のものを削除します。`src/queries/` の外や `.sql` 以外の名前へ移した SQL はバケットから削除し、逆に移してきた SQL はアップロードします。`src/queries/<パス>` は `gs://<バケット>/queries/<パス>` に置かれます |

Terraform（`infra/`）と Workflows の定義（`src/workflows/`）は、GitHub Actions では反映しません。

PR では [ci.yml](.github/workflows/ci.yml) が、Google Cloud に接続せずに次の検査を実行します。

| ジョブ | 検査 |
| --- | --- |
| docker-build | Dockerfile があるサービスの `docker build` |
| ruff | `ruff check` |
| terraform | `terraform fmt -check -recursive infra` と、`infra/environments/prod` での `terraform validate` |

Google Cloud への認証には Workload Identity 連携を使います。GitHub リポジトリの Secrets に次の値を設定します。

| Secret | 使うワークフロー | 内容 |
| --- | --- | --- |
| `GC_WORKLOAD_IDENTITY_PROVIDER` | 両方 | Workload Identity プロバイダ |
| `GC_SERVICE_ACCOUNT` | 両方 | 認証に使うサービスアカウント。Cloud Run サービスの実行サービスアカウントにもなります |
| `GC_PROJECT_ID` | deploy-gc-cloudrun.yml | プロジェクト ID |
| `GC_REGION` | deploy-gc-cloudrun.yml | Artifact Registry と Cloud Run のリージョン |
| `GCS_BUCKET_NAME` | upload-gcs.yml | SQL のアップロード先のバケット名 |

## Workflows の定義の反映

`src/workflows/` の定義は、Google Cloud コンソールか `gcloud workflows deploy` でデプロイします。定義は次の値を[ユーザー定義の環境変数](https://docs.cloud.google.com/workflows/docs/use-environment-variables)から読むため、デプロイのときに設定します。

| 環境変数 | 内容 |
| --- | --- |
| `GCS_BUCKET_NAME` | SQL を読み込むバケット名。upload-gcs.yml の Secret `GCS_BUCKET_NAME` と同じバケットを指定します |

gcloud CLI では `--set-env-vars` で設定します。コンソールでは、ワークフローの作成・編集の画面にある環境変数の欄で設定します。

```bash
gcloud workflows deploy <ワークフロー名> \
  --source=src/workflows/baseball-management.yml \
  --location=<リージョン> \
  --set-env-vars=GCS_BUCKET_NAME=<バケット名>
```

## ローカルでの実行

Dockerfile があるサービス（api-service）は、イメージをビルドして起動できます。

```bash
cd src/functions/api-service
docker build -t api-service .
docker run -p 8080:8080 api-service
```

`http://localhost:8080/` にリクエストすると、Dockerfile の `CMD` で `--target` に指定した関数が応答します。

Dockerfile がないサービスは、仮想環境に依存をインストールしてから Functions Framework で起動します。

```bash
cd src/functions/worker-service
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
functions-framework --target main --port 8081
```
