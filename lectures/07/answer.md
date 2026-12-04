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

- どこまで進んだか：実装
- やったこと：STEP 1〜5 で初回デプロイ（plan → apply）を行い、公開 URL からログインして質問・回答を確認した。ログインなしの API 呼び出しが 401 になること、Lambda のログでモデル名・トークン数・実行時間を確認し、ログの usage から推論の月額を試算した。実装では、Lambda の生成設定 `maxTokens` を 512 → 50 に変えて再デプロイし、同じ質問で前後の回答を比べてから、元の 512 に戻した。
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
  - AI（Claude Code）を使った箇所：講義資料の要約、plan・apply・curl・ログの出力が想定どおりかの確認、実装で変更する箇所（`maxTokens`）の提案と手順の案内、answer.md の下書き作成。
  - 自分で確かめた範囲：基礎までに必要な演習の実行手順（コマンド）は、すべて自分で Codespaces のターミナルで実行し、結果を確かめた（ブランチの作成、AWS へのログイン、state の保存先の作成と画面のビルド、`terraform init` / `plan` / `apply`、画面からのログインと質問、`curl` による 401 の確認、Lambda のログの表示、commit と push）。実装でも、`index.py` の変更・plan・apply・ログの確認・元に戻す操作は、すべて自分でターミナルで実行し、plan の差分を読んでから apply した。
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

- 片付けの状況：後で行う（予定の時期：2026/12/07）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
