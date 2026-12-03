# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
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

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2L2P5WO3HXUQ8
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：2026-12-03T01:25:34.179000+00:00 2026/12/03/[$LATEST]c11e0414668a4bbfbc8dffbb2bceff7d Using model: us.amazon.nova-lite-v1:0
2026-12-03T01:25:35.507000+00:00 2026/12/03/[$LATEST]c11e0414668a4bbfbc8dffbb2bceff7d Bedrock response: {"output": {"message": {"content": [{"text": "「The gist of lecture」とは、講義やスピーチの要点や核心部分を指します。これは、講義やスピーチで提示された情報を簡潔にまとめたもので、主要なテーマ、重要なポイント、結論などを簡潔に説明したものです。この表現は、講義や講演を聞いた後に、その内容を要約して伝える際によく使われます。\n\n例えば、講義の後に友人に「The gist of the lecture was...」と言うことができます。これにより、友人は講義の主な内容や重要なポイントを素早く理解することができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 139, "totalTokens": 145, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T01:25:35.520000+00:00 2026/12/03/[$LATEST]c11e0414668a4bbfbc8dffbb2bceff7d REPORT RequestId: 492eea8c-c633-41aa-871c-c4236c246df7 Duration: 3171.44 ms    Billed Duration: 3509 ms        Memory Size: 128 MB  Max Memory Used: 90 MB  Init Duration: 336.81 ms

```text

```

- 気づき・疑問：Terraformを利用することで、AWS上にリソースを作成する前に、作成や変更、削除されるリソースや権限を確認できることが分かった。また、不完全なplanではapplyが実行されないことから、意図しない変更を防ぐ仕組みについても学ぶことができた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：
  Terraformを使って、Amazon Bedrockを利用したチャットアプリをAWS上にデプロイした。36個のリソースを作成し、ログインやチャットの動作、未認証アクセスの拒否を確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算）：

  **動作**

  CloudWatch Logsから以下の内容を確認した。

  - 実行時刻：2026-12-03 01:25:34（UTC）
  - 使用モデル：us.amazon.nova-lite-v1:0
  - 入力トークン数：6
  - 出力トークン数：139
  - 合計トークン数：145
  - Lambdaの実行時間：3171.44 ms
  - メモリサイズ：128 MB
  - 最大メモリ使用量：90 MB

  **公開範囲**

  CloudFrontのURLには誰でもアクセスできるが、チャットを利用できるのは登録されたユーザーのみである。また、一般ユーザーはサインアップできない。ログインせずにAPIを呼び出したところ、HTTP/2 401が返された。

  **構成**

  - CloudFront：画面の配信
  - S3：画面ファイルの保存
  - Cognito：ユーザー認証
  - API Gateway：APIの入口
  - Lambda：アプリケーションの処理
  - Bedrock：AIによる回答の生成
  - CloudWatch Logs：ログの管理
  - S3（state用）：Terraformのstateの保存

  **月額試算**

  利用者100人が1日10回、月20日利用すると仮定した。

  - 月間質問数：100 × 10 × 20 = 20,000回
  - 入力トークン数：6 / 回
  - 出力トークン数：139 / 回
  - 入力単価：0.00006ドル / 1,000トークン
  - 出力単価：0.00024ドル / 1,000トークン

  月額推論費用：
  20,000 × (6 × 0.00006 / 1000 + 139 × 0.00024 / 1000)
  = 0.6744ドル/月

  今回のログを基に計算すると、月額約0.67ドルとなった。
  無料利用枠は適用しておらず、LambdaやS3などの他のサービスの料金は含めていない。

  参考：https://aws.amazon.com/bedrock/pricing/

- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを使って、エラーの原因調査やコマンドの確認、月額費用の計算を行った。デプロイやチャットアプリの動作確認、ログの取得は自分で行った。

- 気づき・疑問：
  今回の演習を通して、AWSのそれぞれのサービスがどのような役割を持ち、連携して一つのアプリケーションを構成しているのかを理解できた。また、AIの利用料金を実際のトークン数から計算できることも分かった。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
