# Lambda の Blue/Green・カナリアデプロイ

## 実装した場所と内容

- `simplechat/terraform/lambda.tf`
  - `aws_lambda_function.chat` に `publish = true` を設定しました。コードや環境変数などが更新されると Lambda の新しい番号付きバージョンが発行され、発行済みバージョンを Blue / Green として扱えます。
- `simplechat/terraform/lambda_alias.tf`（新規）
  - `live` エイリアスを追加しました。既定では最新バージョンを指し、`stable_version` 指定時はそのバージョンを安定版（Blue）として使います。
  - `canary_weight` が 0 より大きい場合、最新バージョン（Green）へ指定割合のトラフィックをルーティングします。Blue と Green に同じバージョンを指定したり、安定版を指定せずにカナリアを設定したりする構成は Terraform の precondition で拒否します。
- `simplechat/terraform/variables.tf`
  - `stable_version` と `canary_weight` を追加し、バージョン番号と割合の範囲を検証します。
- `simplechat/terraform/api_gateway.tf`
  - `POST /chat` の Lambda 統合先を関数の `$LATEST` ではなく `live` エイリアスに変更しました。
  - API Gateway の Lambda 呼び出し許可にも `live` の qualifier を指定し、エイリアス経由の呼び出しだけが許可されるようにしました。
- `simplechat/terraform/outputs.tf`
  - `chat_lambda_latest_version` を追加し、Green の番号を `terraform output chat_lambda_latest_version` で確認できるようにしました。

## 試す手順

課題の [発展2](./problem.md#発展2の進め方bluegreen-で切り替え切り戻す) に従います。最初に Terraform の plan を確認し、Lambda の発行有効化、`live` エイリアスの作成、API Gateway の接続先と権限の変更以外に想定外の削除・置き換えがないことを確認してから適用してください。

1. `simplechat/terraform` で `terraform plan -out=day7.tfplan` を実行して差分を確認し、承認できる場合だけ `terraform apply day7.tfplan` を実行します。初回発行バージョンを `terraform output chat_lambda_latest_version` で控えます。
2. `terraform.tfvars` の `model_id` を変え、`stable_version` に控えた番号、`canary_weight = 0.1` を設定します。plan で新バージョンの発行と alias の重み付けを確認してから適用します。
3. 課題の `aws lambda invoke --function-name "${FN}:live"` の例で複数回呼び、返る `ExecutedVersion` を数えます。CloudWatch Logs でバージョンごとの `Using model:`、エラー、`REPORT` の `Duration` も見ます。
4. 合格基準を満たした場合は `stable_version` を Green の番号に変え、`canary_weight = 0` にして全量を切り替えます。問題があれば Blue の番号に戻して `canary_weight = 0` にし、切り戻します。いずれも plan を確認してから apply します。
5. CLI でエイリアスを直接変更する緊急切り戻しを試した場合は、続けて `terraform plan` を実行し、Terraform の設定と AWS の実状態をどちらにそろえたか記録します。

`stable_version` と `canary_weight` は `terraform.tfvars` に置く設定です。値を切り替えるたびに plan を確認してください。`canary_weight = 0.1` は厳密に 10% の実リクエストを保証するものではなく、短い試行では観測割合にばらつきます。カナリアの評価条件は Green にトラフィックを流す前に決めてください。

## 実行状況

Terraform の構成変更とローカル検証のみを行いました。AWS のリソースを変更する `terraform apply` はこの作業では実行していません。実環境に反映する前に、AWS の対象アカウントを確認して plan を読み、本人が apply を承認してください。