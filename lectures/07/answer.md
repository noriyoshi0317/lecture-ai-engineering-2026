# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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


```

- STEP 4 の apply の最後の行：保存したplanのapply時に「Saved plan is stale」が発生した。その後、terraform state listで既存リソースを確認し、terraform planで「No changes.」を確認した。実際のAWS構成とTerraformの定義が一致していたため、applyの再実行は不要と判断した。
- STEP 4 の `cloudfront_distribution_id`：E3FUZWALBF1E9T
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP 401 Unauthorized

- STEP 5 の Lambda のログ（実行結果の抜粋・要約）：

```text
Bedrock response:
inputTokens: 9
outputTokens: 512
totalTokens: 521
stopReason: max_tokens

REPORT:
Duration: 4942.24 ms
Billed Duration: 5218 ms
Memory Size: 128 MB
Max Memory Used: 90 MB
Init Duration: 275.02 ms
```




- 気づき・疑問：
Terraformによる構成管理と、CloudFront、Cognito、API Gateway、Lambda、Bedrockの連携を理解した。保存したplanが古くなり適用できなかった経験から、stateと実際の構成を照合する重要性を学んだ。また、出力上限で回答が途中終了したため、応答品質とコストの両立が今後の課題である。


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformを用いてAWS上にチャットアプリを構築し、CloudFront、S3、Cognito、API Gateway、Lambda、Amazon Bedrockの連携と動作を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作：ログイン後に質問を送信し、AIから正常に回答が返った。
  - 公開範囲：CloudFrontの画面にはアクセスできるが、チャットAPIにはCognito認証が必要である。
    未認証のAPI呼び出しではHTTP 401を確認した。利用者は事前登録したメールアドレスに限定される。
  - 構成：CloudFrontとS3で画面を配信し、Cognitoで認証、API GatewayとLambdaで処理、Amazon BedrockのNova Liteで回答を生成した。
    実行ログはCloudWatch Logsで確認した。
  - 実測：入力9トークン、出力512トークン、Lambda実行時間4942.24ms。回答はmax_tokensにより途中で終了した。
  - 月額試算：月20,000回質問し、毎回入力9・出力512トークンと仮定した場合、Nova Liteの推論費用は約2.47 USD/月となる。
    Lambda、CloudFront、S3などの費用は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを利用して操作手順やエラー対応を確認した。
  AWS認証、Terraformのplan、チャット応答、APIの401応答、Lambdaログは自分で実行・確認した。
- 気づき・疑問：AIアプリを安全に公開するには、複数のAWSサービスの
  役割と連携を理解する必要があると学んだ。また、Terraformのstate管理、認証、実行ログ、コスト管理の重要性を実感した。
  今後は回答の出力上限を調整し、応答品質と費用のバランスを検討したい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：Versions 11件、DeleteMarkers 6件を削除し、state保存用S3バケットの削除が完了した。
