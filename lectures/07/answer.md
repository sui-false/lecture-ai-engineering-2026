# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
 # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

  # aws_lambda_permission.api_gateway will be created
  + resource "aws_lambda_permission" "api_gateway" {
      + action              = "lambda:InvokeFunction"
      + function_name       = "simplechat-chat"
      + id                  = (known after apply)
      + principal           = "apigateway.amazonaws.com"
      + region              = "us-east-1"
      + source_arn          = (known after apply)
      + statement_id        = "AllowAPIGatewayInvoke"
      + statement_id_prefix = (known after apply)
    }

  # aws_s3_bucket.website will be created
  + resource "aws_s3_bucket" "website" {
      + acceleration_status         = (known after apply)
      + acl                         = (known after apply)
      + arn                         = (known after apply)
      + bucket                      = (known after apply)
      + bucket_domain_name          = (known after apply)
      + bucket_namespace            = (known after apply)
      + bucket_prefix               = "simplechat-web-"
      + bucket_region               = (known after apply)
      + bucket_regional_domain_name = (known after apply)
      + force_destroy               = true
      + hosted_zone_id              = (known after apply)
      + id                          = (known after apply)
      + object_lock_enabled         = (known after apply)
      + policy                      = (known after apply)
      + region                      = "us-east-1"
      + request_payer               = (known after apply)
      + tags_all                    = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + website_domain              = (known after apply)
      + website_endpoint            = (known after apply)

      + cors_rule (known after apply)

      + grant (known after apply)

      + lifecycle_rule (known after apply)

      + logging (known after apply)

      + object_lock_configuration (known after apply)

      + replication_configuration (known after apply)

      + server_side_encryption_configuration (known after apply)

      + versioning (known after apply)

      + website (known after apply)
    }

  # aws_s3_bucket_cors_configuration.website will be created
  + resource "aws_s3_bucket_cors_configuration" "website" {
      + bucket = (known after apply)
      + id     = (known after apply)
      + region = "us-east-1"

      + cors_rule {
          + allowed_headers = [
              + "*",
            ]
          + allowed_methods = [
              + "GET",
              + "HEAD",
            ]
          + allowed_origins = [
              + "*",
            ]
          + expose_headers  = []
            id              = null
          + max_age_seconds = 3000
        }
    }

  # aws_s3_bucket_policy.website will be created
  + resource "aws_s3_bucket_policy" "website" {
      + bucket = (known after apply)
      + id     = (known after apply)
      + policy = (known after apply)
      + region = "us-east-1"
    }

  # aws_s3_bucket_public_access_block.website will be created
  + resource "aws_s3_bucket_public_access_block" "website" {
      + block_public_acls       = true
      + block_public_policy     = true
      + bucket                  = (known after apply)
      + id                      = (known after apply)
      + ignore_public_acls      = true
      + region                  = "us-east-1"
      + restrict_public_buckets = true
    }

  # aws_s3_object.config_js will be created
  + resource "aws_s3_object" "config_js" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + cache_control          = "no-cache"
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content                = (known after apply)
      + content_type           = "application/javascript"
      + etag                   = (known after apply)
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "config.js"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

  # aws_s3_object.frontend["assets/index-CcxwEGk7.css"] will be created
  + resource "aws_s3_object" "frontend" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content_type           = "text/css"
      + etag                   = "af67ed714e0704e97e2ef2475b40ab1b"
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "assets/index-CcxwEGk7.css"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + source                 = "./../frontend/build/assets/index-CcxwEGk7.css"
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

  # aws_s3_object.frontend["assets/index-Y9S7VBKr.js"] will be created
  + resource "aws_s3_object" "frontend" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content_type           = "application/javascript"
      + etag                   = "799bd69ef2ea4fdfcf849ec9ffedbb96"
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "assets/index-Y9S7VBKr.js"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + source                 = "./../frontend/build/assets/index-Y9S7VBKr.js"
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

  # aws_s3_object.index_html will be created
  + resource "aws_s3_object" "index_html" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + cache_control          = "no-cache"
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content                = <<-EOT
            <!DOCTYPE html>
            <html lang="ja">
              <head>
                <meta charset="utf-8" />
                <meta name="viewport" content="width=device-width, initial-scale=1" />
                <meta name="theme-color" content="#000000" />
                <meta
                  name="description"
                  content="Amazon Bedrock を使用したチャットボットアプリケーション"
                />
                <title>Bedrock チャットボット</title>
                <!-- デプロイ時に、Terraform がここに config.js（API の URL など）を読み込むタグを差し込む -->
                <script type="module" crossorigin src="/assets/index-Y9S7VBKr.js"></script>
                <link rel="stylesheet" crossorigin href="/assets/index-CcxwEGk7.css">
              <script src="/config.js"></script></head>
              <body>
                <noscript>このアプリを実行するには、JavaScriptを有効にする必要があります。</noscript>
                <div id="root"></div>
              </body>
            </html>
        EOT
      + content_type           = "text/html"
      + etag                   = (known after apply)
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "index.html"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

Plan: 36 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + api_gateway_url            = (known after apply)
  + aws_account_id             = "<ACCOUNT_ID>"
  + aws_region                 = "us-east-1"
  + chat_api_endpoint          = (known after apply)
  + chat_lambda_function_name  = "simplechat-chat"
  + cloudfront_distribution_id = (known after apply)
  + cloudfront_url             = (known after apply)
  + model_id                   = "us.amazon.nova-lite-v1:0"
  + user_pool_client_id        = (known after apply)
  + user_pool_id               = (known after apply)
  + website_bucket_name        = (known after apply)
```

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
Outputs:

- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E3AROYC5BRE1L6"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-07T06:23:12.470000+00:00 2026/12/07/[$LATEST]4834627f26ea4531a0b689bab63ac589 REPORT RequestId: 3504e8a2-df4e-4c99-a356-f43f44576a0c     Duration: 4439.98 ms    Billed Duration: 4819 ms        Memory Size: 128 MB     Max Memory Used: 92 MB   Init Duration: 378.70 ms

```text

```

- 気づき・疑問：

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->


## 宿題：基礎編

### 1. 動作確認

Terraformを用いて、Amazon Bedrockを利用したチャットアプリケーションをAWS上にデプロイした。

#### Terraformの実行結果

- 作成予定のリソース数：36
- 作成に成功したリソース数：36
- 使用モデル：Amazon Nova Lite
- モデルID：`us.amazon.nova-lite-v1:0`

また、認証情報を付与せずにAPIへアクセスした際に、
HTTPステータスコード401（Unauthorized）が返されることを確認した。

#### CloudWatch Logsによる実行結果の確認

| 項目 | 結果 |
| --- | ---: |
| Lambda実行時間 | 4439.98 ms |
| 課金対象実行時間 | 4819 ms |
| 割当メモリ | 128 MB |
| 最大使用メモリ | 92 MB |
| 初期化時間 | 378.70 ms |
| 入力トークン数 | TODO：実測値を記入 |
| 出力トークン数 | TODO：実測値を記入 |

割り当てられたメモリに対する最大メモリ使用率は、
92 / 128 = 71.9%であった。

今回の実行では128 MBのメモリで処理できている。
ただし、メモリ割当量の最適化には、複数回の実行による
処理時間と使用メモリの比較が必要である。

### 2. 公開範囲

本アプリケーションでは、フロントエンドの公開と
チャット機能の利用権限が分離されている。

| 対象 | 公開範囲 |
| --- | --- |
| CloudFront | URLを知っている利用者がアクセス可能 |
| Cognito | 登録されたユーザーが認証可能 |
| チャット機能 | 認証済みユーザーのみ利用可能 |
| API Gateway | 有効な認証トークンを持つユーザーのみ利用可能 |
| S3 | 原則として直接の一般公開を行わない |
| Lambda | API Gateway等の許可された経路から実行 |
| Bedrock | IAMで許可されたLambdaから呼び出す |

フロントエンド自体はインターネット上に公開されているが、
Amazon Cognitoによる認証を導入することで、
第三者によるLLMの無断利用を防止する構成となっている。

また、未認証のAPIリクエストに対してHTTP 401が
返されたことから、未認証アクセスが拒否されることを確認した。

### 3. AWSのシステム構成

#### 構成図

```mermaid
flowchart TD
    U[User]
    CF[Amazon CloudFront]
    S3[Amazon S3]
    CG[Amazon Cognito]
    API[Amazon API Gateway]
    L[AWS Lambda]
    B[Amazon Bedrock<br/>Amazon Nova Lite]
    CW[Amazon CloudWatch Logs]

    U -->|HTTPS| CF
    CF -->|静的ファイル取得| S3
    U -->|ログイン・認証| CG
    CG -->|認証トークン| U
    U -->|認証済みAPIリクエスト| API
    API --> L
    L -->|推論リクエスト| B
    B -->|生成結果| L
    L -->|実行ログ| CW
```

#### 各AWSサービスの役割

| AWSサービス | 役割 |
| --- | --- |
| Amazon CloudFront | フロントエンドのHTTPS配信 |
| Amazon S3 | HTML、CSS、JavaScript等の静的ファイルの保存 |
| Amazon Cognito | ユーザー認証および認証トークンの発行 |
| Amazon API Gateway | APIリクエストの受付と認証 |
| AWS Lambda | リクエストの処理およびBedrockの呼び出し |
| Amazon Bedrock | LLMによる回答生成 |
| Amazon CloudWatch Logs | 実行ログ、エラー、使用リソース等の記録 |
| AWS IAM | 各サービス間のアクセス権限の管理 |
| Amazon S3（Terraform State） | Terraformの状態管理 |

本構成はサーバーレスアーキテクチャを採用している。

常時稼働するEC2インスタンス等を必要とせず、
利用量に応じて計算リソースを使用するため、
利用頻度が低いアプリケーションにおいても
運用コストを抑えられると考えられる。

### 4. 月額費用の試算

#### 4.1 利用条件

以下の利用条件を仮定して、月額費用を試算する。

| 項目 | 仮定値 |
| --- | ---: |
| ユーザー数 | 100人 |
| 1人あたりの1日の質問数 | 10回 |
| 月間利用日数 | 20日 |
| 月間APIリクエスト数 | 20,000回 |
| 1回あたりの入力トークン数 | 500 tokens |
| 1回あたりの出力トークン数 | 300 tokens |
| Lambda割当メモリ | 128 MB |
| Lambda課金対象実行時間 | 4.819秒 |
| S3ストレージ使用量 | 0.1 GB |
| CloudFrontデータ転送量 | 1 GB/月 |
| CloudFront HTTPSリクエスト数 | 100,000回/月 |
| CloudWatchログ生成量 | 0.1 GB/月 |

トークン数、ユーザー数、データ転送量等は
試算のために設定した仮定値である。
Lambdaの課金対象実行時間については実測値を使用した。

#### 4.2 Amazon Bedrockの費用

Amazon Nova Liteのオンデマンド推論料金について、
以下の単価を仮定する。

| 項目 | 単価 |
| --- | ---: |
| 入力トークン | $0.06 / 1M tokens |
| 出力トークン | $0.24 / 1M tokens |

月間リクエスト数は以下の通りである。

$$
N = 100 \times 10 \times 20 = 20000
$$

月間入力トークン数は、

$$
T_{in} = 20000 \times 500 = 10000000
$$

月間出力トークン数は、

$$
T_{out} = 20000 \times 300 = 6000000
$$

したがって、入力トークンに対する費用は、

$$
C_{in} = \frac{10000000}{10^6} \times 0.06
= 0.60 \ \mathrm{USD}
$$

出力トークンに対する費用は、

$$
C_{out} = \frac{6000000}{10^6} \times 0.24
= 1.44 \ \mathrm{USD}
$$

以上より、Amazon Bedrockの月額費用は、

$$
C_{Bedrock} = 0.60 + 1.44
= 2.04 \ \mathrm{USD/month}
$$

となる。

#### 4.3 AWS Lambdaの費用

Lambdaの割当メモリは128 MBであるため、

$$
M = \frac{128}{1024} = 0.125 \ \mathrm{GB}
$$

月間の計算リソース使用量は、

$$
G = 20000 \times 4.819 \times 0.125
= 12047.5 \ \mathrm{GB \cdot s}
$$

計算リソースの単価を
$0.0000166667 / GB-secondと仮定すると、

$$
C_{compute} = 12047.5 \times 0.0000166667
\simeq 0.201 \ \mathrm{USD}
$$

リクエスト料金を$0.20 / 100万リクエストとすると、

$$
C_{request} = \frac{20000}{10^6} \times 0.20
= 0.004 \ \mathrm{USD}
$$

したがって、無料枠を考慮しない場合の
Lambdaの月額費用は約$0.205となる。

#### 4.4 Amazon API Gatewayの費用

HTTP APIの料金を$1.00 / 100万リクエストと仮定する。

$$
C_{API} = \frac{20000}{10^6} \times 1.00
= 0.02 \ \mathrm{USD}
$$

#### 4.5 月額費用の合計

その他のAWSサービスについても、
小規模な利用を想定して概算する。

| AWSサービス | 推定月額費用（USD） |
| --- | ---: |
| Amazon Bedrock | $2.040 |
| AWS Lambda | $0.205 |
| Amazon API Gateway | $0.020 |
| Amazon S3（ストレージのみ） | $0.0023 |
| Amazon CloudFront | 約$0.20 |
| Amazon Cognito | $0.00（無料枠適用を仮定） |
| Amazon CloudWatch Logs（取り込み） | 約$0.05 |
| **合計** | **約$2.52** |

1 USD = 150 JPYと仮定すると、

$$
C_{total} = 2.52 \times 150
= 378 \ \mathrm{JPY/month}
$$

したがって、上記の利用条件では、
月額約380円で運用できると推定される。

なお、これは概算値であり、実際の料金はリージョン、
利用量、無料枠、料金プラン、為替レート等によって変動する。
S3のリクエスト料金やログの長期保存料金など、
少額の付随費用は省略した。

#### 4.6 利用規模による費用の変化

1人あたりの利用条件を一定とした場合の
Bedrockの推論費用を比較する。

| ユーザー数 | 月間リクエスト数 | Bedrock月額費用 |
| ---: | ---: | ---: |
| 10 | 2,000 | $0.204 |
| 100 | 20,000 | $2.04 |
| 1,000 | 200,000 | $20.40 |
| 10,000 | 2,000,000 | $204.00 |

Bedrockの費用は、入力・出力トークン数が一定であれば、
ユーザー数およびリクエスト数に比例して増加する。

また、今回のモデルでは出力トークンの単価が
入力トークンの単価の4倍であるため、
出力トークン数の制限はコスト削減に有効である。

### 5. 考察

今回の演習を通して、LLMを利用したアプリケーションを
実際に公開するためには、モデルの推論処理だけでなく、
認証、アクセス権限、API、ログ管理およびコスト管理を
考慮する必要があることを理解した。

特に、以下の点が重要であると考える。

- Terraformを利用することで、インフラ構成をコードとして
  管理でき、環境構築の再現性を高められる。
- CognitoとAPI Gatewayによる認証を導入することで、
  第三者による不正利用や意図しない課金を抑制できる。
- CloudWatch Logsを利用することで、処理時間や
  メモリ使用量等を定量的に評価できる。
- LLMの利用料金はトークン数に依存するため、
  プロンプトや会話履歴、最大出力トークン数の管理が重要である。
- サーバーレス構成は、小規模かつ利用頻度が変動する
  アプリケーションの運用に適している。

今後、さらなるコスト削減を行う場合には、
会話履歴の圧縮、最大出力トークン数の制限、
Lambdaのメモリ割当量の最適化等が考えられる。

### 6. 参考資料

- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Amazon API Gateway Pricing](https://aws.amazon.com/api-gateway/pricing/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)
- [Amazon Cognito Pricing](https://aws.amazon.com/cognito/pricing/)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)

### 7. AIの利用

ChatGPTを利用して、AWSのシステム構成の整理、
月額費用の試算、計算式の整理およびMarkdown形式での
文章作成を行った。

### 8. 片付け

TODO：実際の削除状況、または削除予定日を記載する。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
