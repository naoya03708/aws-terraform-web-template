# aws-terraform-web-template

[![terraform-ci](https://github.com/naoya03708/aws-terraform-web-template/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/naoya03708/aws-terraform-web-template/actions/workflows/terraform-ci.yml)

AWS 上の標準的な Web アプリ基盤（VPC / ALB / ECS Fargate / RDS PostgreSQL）を、Terraform + Terragrunt でコード化したテンプレートです。dev / prod の環境差分は tfvars だけで表現し、state 用 S3 バケットの事前作成は不要です。

## 特徴

- **Terraform + Terragrunt**: state 用 S3 バケットを自動作成。ロックは S3 ネイティブ。環境差分は tfvars のみ
- **トランクベース開発の CI/CD**: PR で静的チェックと plan、main で dev へ自動 apply、タグ + 承認で prod へ昇格。AWS 認証は GitHub OIDC（長期キーなし）
- **SLO ベースの監視**: エラーバジェット消費率アラーム、緊急度別通知、SLO ダッシュボード
- **本番向け機能をフラグで切替**: HTTPS（ACM）、オートスケール、WAF
- **品質ゲート**: fmt / validate / tflint / trivy / `terraform test`（モックプロバイダ）

## ドキュメント

| | |
| --- | --- |
| [docs/adr/](docs/adr/) | 設計判断の記録（state 管理、ブランチ戦略、SLO アラーム、NAT、Secrets、OIDC） |
| [docs/slo.md](docs/slo.md) | SLI/SLO の定義とアラームごとの一次対応（runbook） |
| [docs/cost.md](docs/cost.md) | dev / prod の月額概算とコスト削減の余地 |

## 構成図

```mermaid
flowchart LR
  user([Internet]) --> alb
  subgraph vpc[VPC]
    subgraph pub[Public Subnets]
      alb[ALB]
      nat[NAT Gateway]
    end
    subgraph pri[Private Subnets]
      ecs[ECS Fargate Service]
      rds[(RDS PostgreSQL)]
    end
  end
  alb -->|HTTP| ecs
  ecs -->|5432| rds
  ecs -.->|image pull / Secrets Manager| nat
  rds -.->|master password| sm[(Secrets Manager)]
```

## ディレクトリ構成

```text
.
├── main.tf / variables.tf / outputs.tf / versions.tf   # ルートモジュール（modules を呼び出す）
├── terragrunt.hcl        # state バックエンド自動作成 + 環境別 tfvars の切替
├── dev.tfvars            # dev 環境の差分（小規模・単一NAT・削除保護なし）
├── prod.tfvars           # prod 環境の差分（マルチAZ・NAT冗長・削除保護あり）
├── modules/
│   ├── vpc/              # VPC / Subnet / IGW / NAT / Route Table
│   ├── ecs/              # ALB / ECS Fargate / IAM 実行ロール / CloudWatch Logs
│   ├── rds/              # RDS PostgreSQL / Subnet Group / Security Group
│   ├── waf/              # WAF（AWS マネージドルール）
│   └── monitoring/       # SLO アラーム / SNS / ダッシュボード
├── docs/slo.md           # SLO・アラーム設計と一次対応(runbook)
├── .devcontainer/        # terraform, terragrunt, tflint, aws cli, gh, git 入りの開発環境
├── tests/                # terraform test（モックプロバイダ）
├── bootstrap/github-oidc/ # GitHub Actions 用 OIDC / IAM ロール（初回のみ apply）
└── .github/              # workflows / dependabot / 共通セットアップ action
```

## 設計思想

- **最小権限**: Security Group は `Internet → ALB → ECS → RDS` の参照連鎖のみ許可。RDS は ECS の SG からの 5432 だけ受け付け、パブリックアクセス不可。VPC のデフォルト SG は全ルール削除。ECS の実行ロールは注入するシークレットの読み取りのみ追加許可。
- **機密情報をコードに置かない**: RDS のマスターパスワードは `manage_master_user_password` により Secrets Manager で管理し、ECS タスクへ Secrets として注入。
- **再利用性**: コンポーネントごとに `modules/` 化。環境差分は `dev.tfvars` / `prod.tfvars` のみで、ディレクトリを複製しない。
- **state 管理**: Terragrunt の `remote_state` が S3 バケット（バージョニング・暗号化有効）を自動作成。ロックは S3 ネイティブロック（`use_lockfile`、Terraform 1.10+）で、DynamoDB は不要。state キーは `<env>/terraform.tfstate` で環境ごとに分離。

## 使い方

### 1. 開発環境の起動

VS Code で開き、Dev Containers で「Reopen in Container」。terraform / terragrunt / tflint / aws cli / gh / git が利用できます。

```bash
gh auth login                                  # 必要に応じて
aws login --remote --profile <your-profile>    # 表示された URL をブラウザで開いて許可し、コードを貼り付ける（短期認証情報）
export AWS_PROFILE=<your-profile>
export AWS_REGION=ap-northeast-1               # 省略時は ap-northeast-1
```

### 2. 実行

環境は環境変数 `ENV`（既定 `dev`）で切り替えます。

```bash
ENV=dev  terragrunt plan
ENV=dev  terragrunt apply
ENV=prod terragrunt plan
```

初回実行時、`aws-tf-web-tfstate-<account_id>-<region>` バケットが無ければ Terragrunt が作成します。リージョンは `AWS_REGION` で変更できます（既定 `ap-northeast-1`）。

> ⚠️ `apply` すると NAT Gateway / ALB / RDS など課金されるリソースが作成されます。検証後は `ENV=dev terragrunt destroy` で削除してください。

### 3. 本番向けの機能（tfvars で切替）

| 機能 | 変数 | 内容 |
| --- | --- | --- |
| HTTPS | `domain_name` / `route53_zone_id` | 指定時のみ ACM 証明書（DNS 検証）+ 443 リスナー + 80→443 リダイレクト + Route53 エイリアス。未指定なら ALB への HTTP のみ |
| オートスケール | `desired_count`（最小）/ `max_capacity` | ECS サービスを CPU 60% 目標で増減（target tracking） |
| WAF | `enable_waf` | AWS マネージドルール（Common / KnownBadInputs / IP Reputation）を ALB に関連付け。prod は `true` |
| S3 エンドポイント | 常時有効 | S3 ゲートウェイエンドポイント（無料）で ECR レイヤ取得の NAT 通信料を削減 |

### 4. 注意点

- `domain_name` 未指定時は HTTP(80) のみです。公開する本番環境では必ずドメインを設定して HTTPS 化してください。
- 既定のコンテナイメージは `public.ecr.aws/nginx/nginx:stable` です。`container_image` を変更してアプリに差し替えます。

## 監視（SLO ベース）

「ユーザーが困っているか」だけを鳴らす設計です。CPU・メモリなどの原因系メトリクスはダッシュボード表示のみで、アラームにしません（例外は RDS 空き容量のみ）。

- **SLO（仮値）**: 可用性 99.5%（30日）/ 応答時間 p95 500ms 未満（`slo_availability_target` / `slo_latency_threshold_seconds`）
- **可用性アラーム**: エラーバジェット消費率の multi-window multi-burn-rate。急速消費（1h・5m が 14.4 倍超）は page、緩やかな消費（6h・30m が 6 倍超）は ticket
- **誤報対策**: 長窓・短窓の AND、最小リクエスト数ガード、無トラフィック時は正常扱い
- **通知**: 緊急度別の SNS トピック（KMS 暗号化）。`alarm_email` でメール購読
- **ダッシュボード**: 最上段に SLO 達成率・エラーバジェット残量、下段に原因調査用メトリクス

SLI の定義、簡略化している点、アラームごとの一次対応は [docs/slo.md](docs/slo.md) を参照。

## CI/CD（トランクベース開発）

長命ブランチ（develop・環境別ブランチ）は持たず、`main` が常にデプロイ可能な唯一の幹です。作業は短命ブランチ（1〜2日）で行い、PR → squash merge で `main` に取り込みます。未完成の機能は変数（例: `enable_waf = false`）で無効のままマージします。

```mermaid
flowchart LR
  pr[短命ブランチ / PR] -->|terraform-ci + plan| main[main]
  main -->|自動 apply| dev[dev]
  main -->|タグ vX.Y.Z + 承認| prod[prod]
```

| ワークフロー | トリガー | 内容 |
| --- | --- | --- |
| `terraform-ci` | PR / main push | fmt・hcl fmt・validate・`terraform test`・tflint・trivy（AWS 認証不要）。結果は PR コメントに集約 |
| `terraform-plan` | PR | OIDC で dev / prod の `terragrunt plan` を実行し PR コメントに表示（読み取り専用ロール） |
| `terraform-deploy` | main push / タグ `v*` | main → dev へ apply（`AUTO_DEPLOY_DEV=true` の時のみ）、タグ → prod へ apply（Environment の承認が必要。タグが main 上のコミットであることも検証） |

環境ごとにブランチを切らず、**同じコミットを dev → prod へ昇格**させます。AWS の長期アクセスキーは使わず、GitHub OIDC で一時認証情報を取得します。

### CI/CD のセットアップ（初回のみ）

1. 管理者権限で OIDC 連携用の IAM を作成（state はローカル）。
   ```bash
   cd bootstrap/github-oidc && terraform init && terraform apply
   ```
2. 出力されたロール ARN をリポジトリ変数に登録。
   ```bash
   gh variable set AWS_PLAN_ROLE_ARN  --body "<plan_role_arn>"
   gh variable set AWS_APPLY_ROLE_ARN --body "<apply_role_arn>"
   gh variable set AWS_REGION         --body "ap-northeast-1"
   gh variable set AUTO_DEPLOY_DEV    --body "true"   # dev の自動デプロイを有効化する場合のみ
   ```
3. GitHub の Environments に `dev` / `prod` を作成。`prod` には必須レビュアーと「タグ `v*` のみ」のデプロイ制限を設定。
4. `main` のブランチ保護（PR 必須・`terraform-ci` 必須・linear history）と squash merge のみを有効化。

> 変数が未設定の間、plan / deploy ワークフローはスキップされます。apply ロールは検証用に `AdministratorAccess` ですが、引き受け可能なのは GitHub Environment 経由のジョブのみです。

### セキュリティスキャンの除外

`trivy` の指摘のうち意図的に許容しているものは `.trivyignore.yaml` に理由付きで記載しています（ALB の公開、HTTP リスナー、ECS の外向き通信）。

## 検証状況

AWS の実環境（dev、`ap-southeast-2`）で `terragrunt apply` → 動作確認 → `terragrunt destroy` を1回実施しました。

| 区分 | 内容 | 状況 |
| --- | --- | --- |
| 静的チェック・テスト | fmt / validate / tflint / trivy、`terraform test` 16件 | CI で毎回実施・成功 |
| 実環境への適用 | dev を 51 リソース作成（VPC・NAT・ALB・ECS・RDS・監視）、ALB が HTTP 200 を返すこと、ECS が steady state になること | 実施・成功 |
| SLO アラーム | ECS を 0 台にして ALB に 503 を返させ、バーンレートの基礎アラーム4つと複合アラーム2つが `ALARM` になること。レイテンシのアラームは `OK` のまま | 実施・成功 |
| ダッシュボード | 実機で不具合を発見し修正（下記） | 実施・修正済み |
| 後片付け | `terragrunt destroy` で 51 リソースを削除。NAT・ALB・RDS・EIP・ECS・WAF・Secrets・ダッシュボード・アラームが残っていないことを CLI で確認（**Container Insights のログのグループだけは、残った**。下記） | 実施・成功 |
| 未検証 | GitHub OIDC 連携（`bootstrap/github-oidc`）と plan / deploy ワークフロー（下記）、HTTPS（ACM + Route53）、WAF（dev は無効）、オートスケールの実際の増減、prod 環境、SNS のメール通知、アプリ自身が返す 5xx（`HTTPCode_Target_5XX_Count`） | **未実施** |

OIDC 連携は、検証用アカウントが属する組織の SCP が `iam:CreateOpenIDConnectProvider` を明示的に拒否していたため、bootstrap の apply が `AccessDenied` で止まり、実環境では確認できていません（IAM リソースは何も作られていません）。`terraform plan` では 6 リソースの作成計画が出ること、plan 用ロールの state バケット指定が実際のバケットに一致することまでは確認しています。SCP を変更できる環境であれば、`terraform apply -var region=<state バケットのリージョン>` で作成できる想定です。

`destroy` では、ECS の Container Insights が作る CloudWatch Logs のログのグループ（`/aws/ecs/containerinsights/<クラスタ名>/performance`）が消えません（Terraform が作ったものではないため）。検証後に残っていたのは 1 つで、保存容量は 0 バイト、保存期間は 1 日でした（費用への影響はほぼなし）。確認のうえ、手動で削除しました。`destroy` の後は、`aws logs describe-log-groups --log-group-name-prefix /aws/ecs/containerinsights` で、残りを確認してください。

擬似障害は「ターゲット 0 台で ALB 自身が返す 503（`HTTPCode_ELB_5XX_Count`）」で起こしています。アプリが返す 5xx は検証していません。

### 実機で見つかった不具合

ダッシュボードの「可用性（過去30日）」「エラーバジェット残量」が、障害中も `100` を表示していました。式とメトリクスは正しく（30日で評価すると 37.5%）、タイルに `period` を明示していなかったため、最後の 5 分の点（リクエスト 0 件 → 100%）だけが表示されていたのが原因です。`period` を 30 日に指定して修正し、可用性 38.4%・エラーバジェット残量 −12.2K と、障害が反映されることを確認しました。ユニットテストと CI では検出できず、実機で動かして初めて分かった不具合です。

| ダッシュボード（修正後） | 複合アラーム（緊急） | 複合アラーム（チケット） |
| --- | --- | --- |
| ![SLO ダッシュボード](docs/images/dashboard-slo.png) | ![fast-burn](docs/images/alarm-availability-fast-burn.png) | ![slow-burn](docs/images/alarm-availability-slow-burn.png) |

アカウント ID は画像から伏せています。緊急アラームの画像は、撮影時点で復旧して `OK` に戻っていますが、タイムラインに発火した期間が写っています。

## 今後の予定

- 未検証の項目（OIDC 連携、plan / deploy ワークフロー、HTTPS、prod）の実機確認
- GCP 版（別リポジトリ `gcp-terraform-web-template`: Cloud Run / Cloud SQL）の追加
