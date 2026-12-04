# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EOZSJHNOFP2CN`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T06:04:11.569000+00:00 2026/12/04/[$LATEST]791e7b886cb3438ab3df7b0a1445e8a8 Using model: us.amazon.nova-lite-v1:0
2026-12-04T06:04:12.475000+00:00 2026/12/04/[$LATEST]791e7b886cb3438ab3df7b0a1445e8a8 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！こちらはAIのアシスタントなので、お加減という概念はありませんが、お手伝いができれば幸いです。何か質問やお手伝いできることがあれば、どうぞお知らせください。お元気でいられますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 56, "totalTokens": 66, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T06:04:12.490000+00:00 2026/12/04/[$LATEST]791e7b886cb3438ab3df7b0a1445e8a8 REPORT RequestId: 94594c62-ba7d-4f67-9f00-9a8cda6ea9a9    Duration: 2610.67 ms    Billed Duration: 2928 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 316.66 ms
2026-12-04T06:04:24.385000+00:00 2026/12/04/[$LATEST]791e7b886cb3438ab3df7b0a1445e8a8 Using model: us.amazon.nova-lite-v1:0
2026-12-04T06:04:24.990000+00:00 2026/12/04/[$LATEST]791e7b886cb3438ab3df7b0a1445e8a8 Bedrock response: {"output": {"message": {"content": [{"text": "それは素晴らしいことです！何か特別なことを計画しているのでしょうか、それとも普段の日常を楽しんでいるのでしょうか。何かお話ししたいことがあれば、ぜひ聞いてください。元気で過ごせることはとても大切なことですね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 77, "outputTokens": 54, "totalTokens": 131, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T06:04:25.009000+00:00 2026/12/04/[$LATEST]791e7b886cb3438ab3df7b0a1445e8a8 REPORT RequestId: a6032c58-e584-4539-bc5c-a25e85bb7072    Duration: 623.95 ms     Billed Duration: 624 ms Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
  - 1 回目の呼び出しだけ `Init Duration: 316.66 ms` があり、実行時間も 2.6 秒と長かった。2 回目は 0.6 秒で、初回の起動（コールドスタート）の分だけ遅くなることをログで確認できた。
  - 2 回目の `inputTokens` が 10 → 77 に増えていた。会話履歴（前の質問と回答）も入力として毎回送られるため、会話が長くなるほど入力トークン＝料金が増える。
  - ログインせずに API を呼ぶと 401 が返り、Lambda のログには何も出なかった。認証は API Gateway の段階で止まっている。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：STEP 1〜5 で初回デプロイ（plan → apply）を行い、公開 URL からログインして質問・回答を確認した。ログインなしの API 呼び出しが 401 になること、Lambda のログでモデル名・トークン数・実行時間を確認し、ログの usage から推論の月額を試算した。実装では、Lambda の生成設定 `maxTokens` を 512 → 50 に変えて再デプロイし、同じ質問で前後の回答を比べてから、元の 512 に戻した。発展1では、Lambda から Google の Gemini API（`gemini-3.5-flash-lite`）を呼べるようにし、API キーを Secrets Manager に置いて Lambda が実行時に読む形でデプロイして、画面からの会話（履歴つきの 2 往復）をログで確かめたあと、Nova Lite に戻した。発展2（2-1）では、API Gateway が Lambda のエイリアス `live` を呼ぶ構成にし、モデルを Nova Micro に変えた Green（バージョン 2）に 10% だけ流して、事前に決めた基準で確かめてから全体を切り替え、Terraform での切り戻し（12.1 秒）と、AWS CLI での直接の切り戻し（1.6 秒）とそのあとのずれの解消まで行った。2-2 では、同じ流れ（Green＝`maxTokens` を 16 にした版のデプロイ → カナリアの確認 → 切り戻し）を VS Code の GitHub Copilot（エージェントモード）に行わせ、3 か所で報告を読み、plan とログの実物を自分で確かめてから承認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**
    - 2026-12-04 06:04（UTC）に画面から 2 回質問し、どちらも回答が返った。
    - モデル：`us.amazon.nova-lite-v1:0`
    - トークン数：1 回目 入力 10 / 出力 56、2 回目 入力 77 / 出力 54（2 回目は会話履歴を含む）
    - 実行時間：1 回目 2610.67 ms（初回起動 316.66 ms を含む）、2 回目 623.95 ms。メモリは 128 MB 中 90 MB を使用。
  - **公開範囲**
    - 画面の URL（CloudFront）：URL を知っていれば誰でも画面（HTML・JS）を開けるが、ログインできるのは `allowed_emails` に書いた自分のアドレスだけ。
    - サインアップ：できない（`allow_admin_create_user_only = true`。画面に Create Account がない）。
    - API：Cognito のトークンが必要。ログインせずに呼ぶと API Gateway が 401 を返し、Lambda は呼ばれない。
    - S3：パブリックアクセスはすべてブロック。CloudFront（OAC）経由でしか読めない。
    - ログインしないとできないこと：チャットの送信（API の呼び出し）と、Bedrock による回答の生成。
  - **構成**（`terraform state list` で確認）

    | 役割 | リソース |
    |---|---|
    | 画面の配信 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_object.index_html` / `frontend[...]` / `config_js`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口・トークン検証 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`（`COGNITO_USER_POOLS`）、`aws_api_gateway_stage.prod` など |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_lambda_permission.api_gateway` |
    | 推論（回答生成） | Amazon Bedrock（Nova Lite）。`aws_iam_role_policy.chat_lambda_bedrock` で呼び出しを許可 |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`（保持 7 日） |

  - **月額試算**（推論のみ、無料利用枠を引く前）
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
    - 単価（Amazon Nova Lite、us-east-1）：入力 $0.06、出力 $0.24（100 万トークンあたり）
    - ケース A（今回のログ 2 回目の値：入力 77、出力 54）
      20,000 × (77 × 0.06 + 54 × 0.24) ÷ 1,000,000 = 20,000 × 17.58 ÷ 1,000,000 ≒ **$0.35／月**
    - ケース B（会話履歴が長くなる場合を想定：入力 2,000、出力 500）
      20,000 × (2,000 × 0.06 + 500 × 0.24) ÷ 1,000,000 = 20,000 × 240 ÷ 1,000,000 = **$4.80／月**
    - 会話を続けるほど入力トークンが増えるので、実際は A と B の間か、それ以上になる。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は別にかかる。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）を使った箇所：講義資料の要約、plan・apply・curl・ログの出力が想定どおりかの確認、実装で変更する箇所（`maxTokens`）の提案と手順の案内、answer.md の下書き作成。発展1では、Gemini API を呼ぶコード（`invoke_gemini`）とシークレットを読む権限（`lambda.tf`）のパッチの作成、plan の読み方とエラーの切り分けの案内。発展2では、2-1 の手順の案内・判断の基準のたたき台・ログの集計コマンドの作成（Claude Code）と、2-2 の作業そのもの（GitHub Copilot のエージェントモード）。
  - 自分で確かめた範囲：基礎までに必要な演習の実行手順（コマンド）は、すべて自分で Codespaces のターミナルで実行し、結果を確かめた（ブランチの作成、AWS へのログイン、state の保存先の作成と画面のビルド、`terraform init` / `plan` / `apply`、画面からのログインと質問、`curl` による 401 の確認、Lambda のログの表示、commit と push）。実装でも、`index.py` の変更・plan・apply・ログの確認・元に戻す操作は、すべて自分でターミナルで実行し、plan の差分を読んでから apply した。発展1でも、curl での API の確認、シークレットの作成、パッチの適用、plan・apply・画面からの質問・ログの確認・元に戻す操作は、すべて自分で実行し、plan で権限の範囲（シークレット 1 件だけ）とキーの値が出ていないことを確かめてから apply した。発展2の 2-1 は、すべて自分でターミナルで実行し、判断の基準は Green を出す前に自分で決めた。2-2 では、AI の報告だけでなく、`git diff`・`terraform show`・エイリアスの設定・ログの `stopReason` と回答の中身を自分のターミナルで確かめてから承認した。
- 気づき・疑問：
  - **このまま（片付けずに）維持した場合、AWS の維持コストは月にいくらかかるのか？**
  - 今回の構成は CloudFront・API Gateway・Lambda・Bedrock・Cognito など、使った分だけ課金されるサービスが中心なので、誰も使わなければ費用はほとんどかからないと予想している。一方で、S3 の保存料金や CloudWatch Logs の保存料金のように、使わなくても少しずつかかるものもあるはずなので、実際にいくらになるのかを Cost Explorer などで確かめたい。
  - また、Codespaces を停止しても AWS のリソースは動き続けて料金も止まらない（講義資料 p.117）。「開発環境を止めること」と「クラウドの課金を止めること」は別で、使い終わったら `terraform destroy` で片付ける必要があると気づいた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - `simplechat/lambda/index.py` の `inferenceConfig` の `maxTokens` を `512` → `50` に変更した（1 か所だけ）。
  - 理由：回答の長さの上限を下げると、回答が途中で切れる・出力トークンが減るなど、前後の違いをログではっきり確かめられるため。モデルは指定の Nova Lite のまま変えていない（演習のルールで、指定以外のモデルは使わないため）。

```diff
-                "maxTokens": 512,
+                "maxTokens": 50,
```

- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat` だけ（update in-place）。変わる値はコードの指紋 `source_code_hash` と、それに伴う `last_modified` だけで、削除・置換はなかった。

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-04T05:52:11.580+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "lEGtF7LWQqlahH8u/J2Q87zkJUu4TY3Mee44ieCVL+k="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

  - apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：
  - 質問：「クラウドとは何ですか？」

    | | 変更前（maxTokens 512） | 変更後（maxTokens 50） |
    |---|---|---|
    | 時刻（UTC） | 07:09:33 | 07:29:14 |
    | stopReason | `end_turn`（最後まで書き切った） | `max_tokens`（上限で打ち切り） |
    | 入力 / 出力トークン | 143 / 237 | 8 / 50 |
    | 回答 | 3 つの例（コンピューティング・ストレージ・アプリケーション）とまとめまで書いた | 「…クラウドコンピューティングとも呼ばれ、ユーザー」と文の途中で切れた |
    | 実行時間 | 3818 ms（初回起動 320 ms を含む） | 2544 ms（初回起動 278 ms を含む） |

  - 出力トークンはちょうど上限の 50 で止まり、`stopReason` が `max_tokens` になった。`maxTokens` は「料金と待ち時間の上限」として効く一方、小さすぎると回答が途中で切れて使い物にならない。
  - 入力トークンが 143 → 8 と違うのは、変更前は演習のときの会話の続きとして（履歴つきで）送り、変更後は新しい会話で送ったため。`maxTokens` の影響ではない。

```text
2026-12-04T07:29:14.609000+00:00 2026/12/04/[$LATEST]70ed284874a442df8a8bfb8080038894 Using model: us.amazon.nova-lite-v1:0
2026-12-04T07:29:15.430000+00:00 2026/12/04/[$LATEST]70ed284874a442df8a8bfb8080038894 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、インターネットを通じて、リモートにあるサーバーやストレージ、ソフトウェア、サービスなどのリソースを利用できるようにする技術やシステムのことを指します。クラウドコンピューティングとも呼ばれ、ユーザー"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 8, "outputTokens": 50, "totalTokens": 58, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T07:29:15.450000+00:00 2026/12/04/[$LATEST]70ed284874a442df8a8bfb8080038894 REPORT RequestId: 23eeb2f1-4687-49dc-b915-a0530cbf6d08    Duration: 2544.03 ms    Billed Duration: 2823 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 278.01 ms
```

- 戻し方と、戻した結果：
  - 戻し方：`git restore ../lambda/index.py` で `index.py` を元に戻し、`git diff` で差分がないことを確認した。そのあと `terraform plan -out=day7.tfplan` で、`source_code_hash` が `lEGt…` → `97za…`（演習のときの値）に戻る `Plan: 0 to add, 1 to change, 0 to destroy.` であることを確かめてから `terraform apply day7.tfplan` した。
  - apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - 戻した結果：同じ質問（新しい会話）で、`stopReason` が `end_turn` に戻り、回答が最後まで返った（入力 8 / 出力 354 トークン、3829.90 ms）。

```text
2026-12-04T07:33:16.202000+00:00 2026/12/04/[$LATEST]3cfb47c8935247f4b63ed86961c89905 Using model: us.amazon.nova-lite-v1:0
2026-12-04T07:33:18.367000+00:00 2026/12/04/[$LATEST]3cfb47c8935247f4b63ed86961c89905 Bedrock response: （回答本文は省略） "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 354, "totalTokens": 362, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T07:33:18.383000+00:00 2026/12/04/[$LATEST]3cfb47c8935247f4b63ed86961c89905 REPORT RequestId: ec7cc948-a41b-4ba2-87a2-3471949753fd    Duration: 3829.90 ms    Billed Duration: 4144 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 313.50 ms
```

  - 気づき：同じ質問・同じ設定（512）でも、変更前は 237 トークン、戻した後は 354 トークンと、回答の長さと内容が毎回違った（`temperature: 0.7` で生成にばらつきがあるため）。前後比較では、1 回の結果だけで判断せず、`stopReason` のように設定の影響がはっきり出る値で比べるのがよいと分かった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - 接続先：Google の Gemini API（`https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`）
  - モデル：`gemini-3.5-flash-lite`
  - 切り替え方：`terraform.tfvars` の `model_id` を `gemini-3.5-flash-lite` にすると、Lambda の環境変数 `MODEL_ID` が変わる。`index.py` では `MODEL_ID` が `gemini` で始まるときだけ Gemini API を呼び、それ以外は今までどおり Bedrock（Nova Lite）を呼ぶ。画面（フロントエンド）と API Gateway は変えていない。
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：HTTP ヘッダー `x-goog-api-key` に API キーを入れる（AWS の IAM 署名ではない）。
  - リクエスト：`{"contents": [{"role": "user" | "model", "parts": [{"text": "..."}]}], "generationConfig": {"maxOutputTokens": 512, "temperature": 0.7, "topP": 0.9}}`
    - Bedrock（Nova）との違い：会話の役割が `assistant` ではなく `model`、本文が `content` ではなく `parts`、生成設定が `inferenceConfig.maxTokens` ではなく `generationConfig.maxOutputTokens`。画面とやり取りする会話履歴は `user` / `assistant` のままにして、Gemini に送るときだけ `assistant` → `model` に変換した。
  - レスポンス：回答は `candidates[0].content.parts[].text`、終わり方は `candidates[0].finishReason`（`STOP` / `MAX_TOKENS` など）、トークン数は `usageMetadata`（`promptTokenCount` / `candidatesTokenCount`）。
  - Lambda に組み込む前に、Codespaces から `curl` で同じ質問を送り、`finishReason: STOP`・出力 528 トークンで返ることを確かめた。
- API キーの渡し方：
  - Google AI Studio で作ったキーを、Codespaces のシークレット（環境変数 `GEMINI_API_KEY`）から AWS Secrets Manager に登録した：`aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string "$GEMINI_API_KEY"`
  - Terraform では、シークレットを `data "aws_secretsmanager_secret"` で**名前から探して ARN だけ**を使う。キーの値は Terraform の変数・state・コード・Git・Lambda の環境変数のどこにも入れていない（plan にも ARN しか出ないことを確認した）。
  - Lambda には、環境変数でシークレットの ARN（`GEMINI_SECRET_ARN`）だけを渡し、実行時に `secretsmanager:GetSecretValue` で値を読む。読んだキーは、その Lambda の実行環境が続く間は使い回す。
  - 権限は、新しい `aws_iam_role_policy.chat_lambda_gemini` で、このシークレット 1 件に対する `GetSecretValue` だけを許可した（`Resource` を `*` にしない）。
- 観測した失敗と、その原因・修正の根拠：
  - 失敗：Gemini 版の最初の `terraform plan` が `Error: Invalid value for variable … allowed_emails が例のまま（@example.com）です` で止まった（apply 前なので、AWS には何も変更が入っていない）。
  - 原因：ターミナルに、以前の出力（ログ）を誤って貼り付けてしまい、その中にあった `cp terraform.tfvars.example terraform.tfvars` の行が実行されて、`terraform.tfvars` が例の状態に戻っていた。同じとき、ログの `> vite build` などの行から空のファイル（`vite` など）も作られていた。
  - 修正と根拠：エラーが `variables.tf` の入力チェック（validation）によるもので、行番号が `terraform.tfvars line 15` を指していたので、Gemini のコードではなく tfvars が原因と判断した。`sed` で `allowed_account_ids`・`allowed_emails`・`model_id` を書き直し、`grep` で 3 行を確認してから plan し直したところ、予想どおり `Plan: 1 to add, 1 to change, 0 to destroy.` になった。空のファイルは `ls -la` でサイズ 0 を確かめてから消し、`git status` で変更が `index.py` と `lambda.tf` の 2 つだけであることを確認した。
  - 気をつけた点：curl では出力が 528 トークンあったので、アプリの上限（`maxOutputTokens: 512`）では `MAX_TOKENS` で切れる可能性を考え、ログの `finishReason` を確認した。今回は 2 回とも `STOP`（最後まで書き切った）だった。
- plan の差分（Gemini に切り替えるとき）：

```text
  # aws_iam_role_policy.chat_lambda_gemini will be created
  + resource "aws_iam_role_policy" "chat_lambda_gemini" {
      + id          = (known after apply)
      + name        = "gemini-secret-read"
      + name_prefix = (known after apply)
      + policy      = jsonencode(
            {
              + Statement = [
                  + {
                      + Action   = "secretsmanager:GetSecretValue"
                      + Effect   = "Allow"
                      + Resource = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-xHA2lN"
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + role        = "simplechat-chat-lambda-role"
    }

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-04T07:32:32.000+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "hSle+zBVcWOdJoKchadDJvMo6yDO7wfFlqSaorzRcWc="
        tags                           = {}
        # (30 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              + "GEMINI_SECRET_ARN"       = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-xHA2lN"
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "gemini-3.5-flash-lite"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 1 to add, 1 to change, 0 to destroy.
```

  - apply の最後の行：`Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
- 動作の結果（Lambda のログなど）：
  - 画面から「クラウドとは何ですか？」を送り、続けて「3行で要約して」を送った。どちらも画面に回答が返り、ログに `Gemini API error` や `Error:` は出なかった。

    | | 1 回目「クラウドとは何ですか？」 | 2 回目「3行で要約して」 |
    |---|---|---|
    | finishReason | `STOP` | `STOP` |
    | 入力 / 出力トークン | 6 / 444 | **458** / 49 |
    | 実行時間 | 4567 ms（初回起動 331 ms を含む） | 979 ms（初回起動なし） |

  - 2 回目の入力 458 トークンは、1 回目の質問（6）＋ 1 回目の回答（444）＋ 今回の質問の合計にあたる。前の回答が `model` の役割で Gemini に渡り、会話の続きとして扱われたことが分かる。
  - 2 回目は同じ実行環境（ログの `[$LATEST]04b1…` が同じ）が使い回され、初回起動もシークレットの読み直しもなかった。ただし回答が 49 トークンと短いことも、速さの大きな理由である。

```text
2026-12-04T08:01:47.323000+00:00 2026/12/04/[$LATEST]04b1eecc1cfa406688024bc58074edef Using model: gemini-3.5-flash-lite
2026-12-04T08:01:50.134000+00:00 2026/12/04/[$LATEST]04b1eecc1cfa406688024bc58074edef Gemini response: （回答本文は省略） "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 6, "candidatesTokenCount": 444, "totalTokenCount": 450, …}, "modelVersion": "gemini-3.5-flash-lite", …}
2026-12-04T08:01:50.143000+00:00 2026/12/04/[$LATEST]04b1eecc1cfa406688024bc58074edef REPORT RequestId: 5ffff417-7736-4a0f-9ea4-f0c7cc1c6943    Duration: 4567.11 ms    Billed Duration: 4899 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 331.22 ms
2026-12-04T08:07:05.803000+00:00 2026/12/04/[$LATEST]04b1eecc1cfa406688024bc58074edef Using model: gemini-3.5-flash-lite
2026-12-04T08:07:06.754000+00:00 2026/12/04/[$LATEST]04b1eecc1cfa406688024bc58074edef REPORT RequestId: 26c17380-3545-4c1f-94fd-d3541761df45    Duration: 979.31 ms     Billed Duration: 980 ms Memory Size: 128 MB     Max Memory Used: 92 MB
（2 回目の Gemini response から抜き出し） "finishReason": "STOP" / "usageMetadata": {"promptTokenCount": 458, "candidatesTokenCount": 49, "totalTokenCount": 507, …}
```

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - 戻し方：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` でコードを戻し（`git status --short` が空）、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻して plan した。
  - plan：`aws_iam_role_policy.chat_lambda_gemini` の削除、Lambda の `source_code_hash` が `hSle…` → `97za…`（演習のときの値）、環境変数 `GEMINI_SECRET_ARN` の削除と `MODEL_ID` の Nova Lite への変更。最後の行は `Plan: 0 to add, 1 to change, 1 to destroy.`
  - apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`
  - ログ：`2026-12-04T08:11:14.785000+00:00 … Using model: us.amazon.nova-lite-v1:0`（画面から質問し、回答が返った。4440.74 ms）
  - シークレット `simplechat/gemini-api-key` は Terraform の管理外なので残っている（月 $0.40）。片付けのときに `aws secretsmanager delete-secret --secret-id simplechat/gemini-api-key --force-delete-without-recovery` で消す。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - 次のすべてを満たせば切り替え、1 つでも満たさなければ切り戻す（`canary_weight = 0` にして Blue だけに戻す）。

    | 項目 | 基準 |
    |---|---|
    | エラー | Green の呼び出しで、エラー（`FunctionError`、ログの `Error:` の行）が 0 件 |
    | 応答時間 | Green の `Duration` の平均が、Blue の平均の 2 倍以内（コールドスタート＝`Init Duration` がある行は除く） |
    | 回答の中身 | Green の回答が質問に沿っていて、途中で切れていない（`stopReason` が `end_turn`） |
    | 件数が少ないとき | 30 回呼んで Green が 3 件未満なら、もう 30 回呼んでから判断する |

- 2-1 Green の変更：
  - `terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0` に変えた（1 か所だけ。コードは変えていない）。Blue はバージョン 1（Nova Lite）、Green はバージョン 2（Nova Micro）。
  - エイリアス化のために、`lambda.tf` に `publish = true`、`lambda_alias.tf`（新規）にエイリアス `live`、`variables.tf` に `stable_version`・`canary_weight`、`outputs.tf` に `chat_lambda_latest_version` を加え、`api_gateway.tf` の呼び出し先（`uri`）と許可（`qualifier`）をエイリアスに変えた。これらは提出物には含めず、answer.md だけを commit している。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

    | 段階 | plan の最後の行 | 変わったもの |
    |---|---|---|
    | エイリアス化 | `Plan: 3 to add, 3 to change, 2 to destroy.` | エイリアスの作成、Lambda の `publish` を `false → true`、API Gateway の呼び出し先・ステージの変更、許可（`qualifier = "live"`）とデプロイの置き換え。適用後の最初のバージョンは `1` |
    | カナリア | `Plan: 0 to add, 2 to change, 0 to destroy.` | Lambda の `MODEL_ID` を Nova Micro に（バージョン 2 ができる）、エイリアスに `routing_config`（バージョン 2 に 0.1）を追加 |
    | 切り替え | `Plan: 0 to add, 1 to change, 0 to destroy.` | エイリアスの `function_version` が `"1" -> "2"`、`routing_config` が消える |
    | 切り戻し | `Plan: 0 to add, 1 to change, 0 to destroy.` | エイリアスの `function_version` が `"2" -> "1"` だけ（Lambda 本体は変わらない） |

  - エイリアス化の apply の直後は、API Gateway から Lambda を呼ぶ許可の置き換えが反映されるまで待ってから、画面で回答が返ることを確かめた。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - エイリアス `live` を `aws lambda invoke` で 30 回呼んだ結果（`ExecutedVersion`）：バージョン 1 が 26 回（87%）、バージョン 2 が 4 回（13%）。どちらも `FunctionError` はなし。設定した 10% とおおよそ合っており、Green が 3 件以上あったので追加の呼び出しはしなかった。
  - ログ（ログストリーム名の `[1]`・`[2]` でバージョンを見分けた）：

    | | Blue（v1・`Using model: us.amazon.nova-lite-v1:0`） | Green（v2・`Using model: us.amazon.nova-micro-v1:0`） |
    |---|---|---|
    | エラー | 0 | 0 |
    | 応答時間（コールドスタートを除く平均） | 約 1,140 ms | 約 545 ms（コールドスタート 1 回を除く 3 回） |
    | `stopReason` | すべて `end_turn` | すべて `end_turn` |
    | 出力トークン（`Hello` への回答） | 主に 50〜52（画面から送った長い質問の 1 件は 325） | 31〜32 |

  - Green の回答の例：`Hello! How can I assist you today? Whether you have questions, need information, or just want to chat, I'm here to help.`（挨拶に挨拶で返していて、質問に沿っている）
  - Blue の平均が大きいのは、画面から送った長い回答（325 トークン）が含まれるため。`Hello` だけで比べても、Blue は約 400〜860 ms、Green は約 410 ms で、Green が遅いことはなかった。
  - 注意：バージョンごとの集計に使った awk が `Billed Duration:` の `Duration:` も拾っていて、件数が 2 倍に表示された。平均は Duration とほぼ同じ値の Billed Duration を合わせたものなので、判断に影響するずれはないことを、生のログ（`REPORT` の行）と見比べて確かめた。
- 2-1 切り替えたか、切り戻したか、その理由：
  - **切り替えた。** 事前に決めた 4 つの基準（件数 3 件以上・エラー 0 件・応答時間が 2 倍以内・`end_turn` で質問に沿った回答）をすべて満たしたため。
  - `stable_version = "2"`、`canary_weight = 0` にして apply し（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）、エイリアスが `FunctionVersion: 2`・`RoutingConfig: null` になったこと、10 回呼んで `10 2 None`（すべてバージョン 2、エラーなし）になったことを確かめた。
  - 気づき：Green（Nova Micro）の回答は Blue より短かった（31〜32 トークン対 50 前後）。今回の基準には「回答の詳しさ」を入れていなかったので、基準を満たしても、利用者にとって良い変更かどうかまでは判断できていない。モデルを変える変更では、回答の質を見る基準（同じ質問セットでの比較など）も先に決めておくべきだった。
- 2-1 切り戻しにかかった時間：
  - その後、「切り替えたあとに問題が見つかった」想定で、`stable_version = "1"` に戻して plan（`function_version "2" -> "1"` だけ）を確かめてから apply した。
  - `time terraform apply day7.tfplan` の `real` が **12.1 秒**（エイリアスの変更そのものは `Modifications complete after 1s`。残りは state のロック・状態の読み直し・state の保存）。
  - 適用後、10 回呼んで `10 1 None`、ログに `[1] … Using model: us.amazon.nova-lite-v1:0` が出たことを確かめた。`terraform.tfvars` の `model_id` は Nova Micro のままだが、バージョン 1 には作ったときの設定（Nova Lite）が固定されているので、作り直さずに戻せた。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - 緊急時を想定して、`aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` でエイリアスを直接変えた。`real` は **1.6 秒**で、Terraform（12.1 秒）より大幅に速い。
  - そのあとの `terraform plan` で、実物とコードのずれが出た：

```text
  # aws_lambda_alias.live will be updated in-place
  ~ resource "aws_lambda_alias" "live" {
      ~ function_version = "2" -> "1"
        id               = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:live"
        name             = "live"
        # (5 unchanged attributes hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

  - **コードを実物に合わせた**（`terraform.tfvars` を `stable_version = "2"` に書き換え、`terraform plan` で差分なしを確認。エイリアスは `FunctionVersion: 2`・`RoutingConfig: null`）。
  - 理由：CLI での変更は、緊急時に意図して行った判断である。ずれを残したままにすると、次に別の目的で `terraform apply` したときに、その判断が黙って取り消されてしまう。コードに書き戻せば、次の apply で戻ってしまう事故を防げ、変更の記録（tfvars の差分）も残る。逆に、CLI の変更が誤操作だった場合は、`terraform apply` で実物をコードに合わせるべきだと考える。
  - 学んだこと：CLI は速い（1.6 秒）が記録が残らず、Terraform は遅い（12.1 秒）が plan で変更内容を確かめられて state にも残る。緊急時は CLI で素早く戻し、落ち着いたらすぐコードに書き戻す、という 2 段構えにするのがよい。
- 2-2 使った AI と、指示（貼り付け）：
  - AI：VS Code（Codespaces）の GitHub Copilot、エージェントモード。コマンドの実行ごとに確認が出る設定（自動承認はオフ）で使った。AI が開くターミナルでも AWS に入れるよう、`~/.bashrc` に `AWS_PROFILE` を設定した。
  - 開始時の状態：2-1 を終えたときのまま（エイリアス `live` はバージョン 2 ＝ Nova Micro、`stable_version = "2"`、`canary_weight = 0`、plan は差分なし）。
  - Green の変更と基準は 2-1 と変えた：Green は `index.py` の `maxTokens` を 512 → 16（わざと回答が途中で切れる版）、基準には `stopReason` が `max_tokens` でないことを加えた。

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」の手順 3〜5 と同じです（エイリアス化は済んでいます。今の Blue はバージョン 2 で、terraform.tfvars は stable_version = "2"、canary_weight = 0 です）。

Green の変更：simplechat/lambda/index.py の maxTokens を 512 から 16 にする（model_id は変えない）
判断の基準：Green のエラーが 0 件、応答時間（コールドスタートを除く）が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）。Green が 3 件未満なら、もう 30 回呼んでから判断する

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間・stopReason を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と simplechat/lambda/index.py だけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```

- 2-2 ① デプロイの報告と、自分の判断：
  - 1 回目（やり直し前）：Copilot は `terraform state show` を実行し（失敗）、AWS CLI も認証情報が見つからず失敗したあと、「state がなく AWS の認証もない」と判断して、進め方を 3 つから選ばせた。私は「設定だけ canary 10% に進め、plan/apply は自分で行う」を選んだ。すると Copilot は、指示した Green の変更（`maxTokens` を 16）をせずに「既存の Green 設定（Nova Micro）を維持」して `canary_weight = 0.1` にだけ書き換え、plan をしないまま終わった。
  - 自分の判断：承認しなかった。自分で plan すると、新しいバージョンができず、`lambda_alias.tf` の precondition（`canary_weight を 0 より大きくするときは、stable_version に最新より前のバージョンを指定してください`）で止まった（Nova Micro はすでに Blue＝バージョン 2 の設定なので、Blue と Green が同じになる）。tfvars を自分で `canary_weight = 0` に戻し、ルール違反（`terraform state`）と Green の取り違えを指摘して、`cd … && export AWS_PROFILE=…` の後でコマンドを実行するよう指示し直した。
  - 2 回目：Copilot は謝ったうえで `maxTokens` を 16 に変え、tfvars を `stable_version = "2"`・`canary_weight = 0.1` にしたが、また plan を実行せずに止まった。`git diff` で変更が `maxTokens` の 1 か所だけであることを確かめてから、plan の実行を指示した。
  - 3 回目の報告（要約）：`Plan: 0 to add, 2 to change, 0 to destroy.`。Lambda はソースのハッシュが変わり新しいバージョンができる、エイリアスは `routing_config` が加わりバージョン 2 を主に保って Green に 10%、削除・置き換えなし、実行先のアカウントは想定どおり（ID は書かない）。
  - 自分の判断：自分で `terraform show` を見て、`source_code_hash` が `97za…` → `fxEa…` に変わること、`MODEL_ID` と `function_version` が変わらないこと、ほかのリソースが出ないことを確かめてから「承認」と書いた。なお、アカウントの確認は `aws sts get-caller-identity` ではなく、tfvars の `allowed_account_ids` のチェックを通ったことからの推測だった。
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - Copilot の報告（要約）：apply のあと `live` を 30 回呼んだら Green は 0 件だったので、指示どおりもう 30 回呼んだ（計 60 回で Green 3 回）。

    | バージョン | 役割 | 呼び出し数 | エラー | `stopReason` | コールドスタートを除く実行時間 |
    |---|---|---:|---:|---|---:|
    | 2 | Blue | 57 | 0 | `end_turn`: 57 | 平均 531.9 ms（56 回） |
    | 3 | Green | 3 | 0 | `max_tokens`: 3 | 平均 358.3 ms（2 回） |

    提案は**切り戻し**。「時間とエラーの基準は満たすが、Green の回答がすべてトークンの上限で終わっているため」。
  - 自分の判断：自分のターミナルで、エイリアスが `main: "2"`・`canary: {"3": 0.1}` であること、ログで `[2]` が 57 件すべて `end_turn`、`[3]` が 3 件すべて `max_tokens`・出力 16 トークンであることを確かめた。Green の回答は `Hello! How can I assist you today? Whether you have a question, need` と文の途中で切れていた。報告と一致したので、切り戻しを承認した。
  - 気づき：Green はエラーが 0 件で、応答も Blue より速かった。回数とエラーと応答時間だけを見ていたら「切り替え」と判断していたはずで、`stopReason` と回答の中身を基準に入れていたから見つけられた。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - Copilot の報告（要約）：tfvars の `canary_weight` を 0 にし（`stable_version = "2"` のまま）、`Plan: 0 to add, 1 to change, 0 to destroy.`。変更は `aws_lambda_alias.live` だけで、バージョン 3 の重み 0.1 を消す。削除・置き換えなし。今回は指示どおり plan で止まった。
  - 自分の判断：自分で `terraform show` を見て、`- routing_config { - "3" = 0.1 }` だけで `function_version` と Lambda 本体が変わらないことを確かめてから承認した。
  - 適用後の報告：`Apply complete!`（1 change）、エイリアスは `FunctionVersion: 2`・`RoutingConfig: null`、`live` を 10 回呼んで 10 回ともバージョン 2。利用者に届くのは、回答が切れない Blue（バージョン 2）だけに戻った。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - **ルール違反**：禁止した `terraform state show` を実行した（読み取りだけで、失敗したが、確認なしに禁止したコマンドを選んだ）。
  - **指示の取り違え**：Green の変更（`maxTokens` を 16）を無視して、すでに Blue の設定である Nova Micro を Green と思い込んだ。このまま進めていたら、Blue と Green が同じになる意味のないカナリアだった（Terraform の precondition が plan の段階で止めた）。
  - **原因を確かめない結論**：AI のターミナルに `AWS_PROFILE` がなかっただけなのに、「state がない・認証がない」と結論し、作業を人に返した。
  - **指示した作業をしない**：「plan を実行して報告して止まる」と 2 回指示したのに、2 回とも plan をせずに止まった（最初に選んだ「plan/apply は自分で行う」を引きずったと思われる）。
  - **指示にない方法**：手順 4 の `aws logs tail` ではなく、CloudWatch Logs Insights（`aws logs start-query`）を何度も使った。読み取りだけで料金もごくわずかだが、手順にない方法だった。壊れたフィルター（`'??'`）のコマンドも実行して失敗していた。
  - **よかった点**：やり直したあとは、①〜③で止まって報告し、承認した plan のファイルだけを `-auto-approve` なしで適用した。アカウント ID は一度も報告に書かなかった。②では基準どおり Green が 3 件になるまで呼び出しを足し、`stopReason` まで確かめて、正しく「切り戻し」を提案した。
  - **2-1 との違い**：2-1 では、自分で手順を進めたので、状態（今の Blue が何か）を取り違えることはなかった。2-2 では、AI が今の状態を読み違え、ルールを破り、指示した作業を飛ばしたので、人は「報告を読んで承認する」だけでは足りず、`git diff`・`terraform show`・`aws lambda get-alias`・ログを毎回自分で確かめる必要があった。AI の報告そのもの（②の表など）は正確で、まとめる速さは AI のほうが上だったが、実行の手間が減った分、確かめる手間が増えた。AI に任せるときは、承認の前に「実物を見る」手順を人の側で決めておくことが大事だと分かった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026/12/04。基礎から発展2まで終えたので、予定の 2026/12/07 より前に片付けた）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed.`
  - 削除の前に `terraform plan -destroy` で対象を確かめた（演習の 36 個 ＋ 発展2のエイリアス `aws_lambda_alias.live` の 37 個で、すべて simplechat のリソース）。CloudFront の削除に 3 分 6 秒かかった。
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
  - state の履歴（`Versions: 48 件`、`DeleteMarkers: 33 件`）も一緒に削除された。
  - 確認のバケット名の入力を一度まちがえたが、スクリプトが「入力がバケット名と一致しないため、中止しました。」で止まり、何も消えなかった。正しい名前を入力し直して削除した。
- 発展1のシークレット：`aws secretsmanager delete-secret --secret-id simplechat/gemini-api-key --force-delete-without-recovery` で削除した（Terraform の管理外なので、destroy では消えない）。
- 残っていないことの確認：AWS CLI で、Lambda・API Gateway・Cognito・CloudFront・S3・CloudWatch Logs・IAM ロール・Secrets Manager に、`simplechat` の名前のものが残っていないことを確かめた（すべて空）。
