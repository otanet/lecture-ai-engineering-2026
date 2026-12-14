# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

- STEP 4 の apply の最後の行：画面の記録が残っていないため転記できず。apply 後の `terraform state list` で、data を除く 36 個のリソースを確認した
- STEP 4 の `cloudfront_distribution_id`：`E1OS1W7TVNJJ0Z`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ：

```text
2026-12-07T07:05:01.740000+00:00 2026/12/07/[$LATEST]d922fb61fd84419aa312ca1538fb1e26 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:05:02.716000+00:00 2026/12/07/[$LATEST]d922fb61fd84419aa312ca1538fb1e26 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなことをお手伝いできますか？何か質問や話したいことがあれば、遠慮なく教えてくださいね。元気で過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 40, "totalTokens": 42, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:05:02.721000+00:00 2026/12/07/[$LATEST]d922fb61fd84419aa312ca1538fb1e26 REPORT RequestId: 0dbfad2b-9f0f-4f9d-89f9-2d1a8d1100e2 Duration: 2720.00 ms Billed Duration: 3060 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 339.60 ms
```

- 気づき・疑問：
  - AWSのログインで、承認コードとユーザー名の入力欄を間違えた
  - リージョンの欄に余分な文字を入れてしまい、あとから直した
  - applyの結果をその場で保存せず、あとで見つからなくなった

## 宿題

- どこまで進んだか：実装
- やったこと：Terraform でチャットアプリを AWS に公開し、ログイン後の回答、ログイン前の 401、Lambda のログを確認して、推論の月額を試算した。実装では、モデルを Nova Lite から Nova Micro に 1 か所だけ変え、plan で差分を読んで反映し、前後の回答・トークン数・時間を比べてから元に戻した。
- 基礎の記録：
  - 動作
    - 時刻：2026-12-07 07:05:01（UTC、日本時間 16:05:01）
    - モデル：`us.amazon.nova-lite-v1:0`
    - トークン数：入力 2、出力 40
    - 実行時間：2720.00 ms（ほかに初期化 339.60 ms）
  - 公開範囲
    - 画面：URL は開けるが、ログインしないとチャットは使えない
    - API：トークンなしでは 401 になる
    - サインアップ：自分では登録できない設定で、`allowed_emails` のアドレスだけが使える
  - 構成
    - 画面の配信：`aws_cloudfront_distribution.website`
    - 画面ファイル：`aws_s3_bucket.website`
    - 認証：`aws_cognito_user_pool.chatbot`
    - API の入口：`aws_api_gateway_rest_api.chatbot`
    - 処理：`aws_lambda_function.chat`
    - 回答の生成：Amazon Bedrock（呼び出す権限は `aws_iam_role_policy.chat_lambda_bedrock`）
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - 月額試算（推論のみ、無料利用枠を引く前）
    - 前提：100 人 × 1 日 10 回 × 20 日 = 20,000 回。1 回は入力 2、出力 40 トークン
    - 単価（100 万トークンあたり）：入力 $0.06、出力 $0.24（第7回講義スライドの値）
    - 入力：20,000 × 2 = 4 万トークン → $0.0024
    - 出力：20,000 × 40 = 80 万トークン → $0.192
    - 合計：約 $0.19／月
    - 短いあいさつ 1 回の値なので、長い質問や会話の継続では高くなる。Lambda などの料金は含まない
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）：手順の案内、コマンドの作成、この記録の下書き、月額の計算、実装の手順の案内と記録の下書き
  - 自分：コマンドの実行、plan の確認、apply、ログインと質問、401 とログの確認、モデルの変更、plan の差分の確認、apply、前後の比較、元に戻す操作
- 気づき・疑問：
  - ログインなしのAPIが401で断られることを、自分で確かめられた
  - 月額が約$0.19と小さかったが、長い会話だとどこまで増えるのか

### 実装・発展1・発展2 の記録

#### 実装
- 変えたところ：terraform.tfvars の model_id を 1 か所だけ変更（us.amazon.nova-lite-v1:0 → us.amazon.nova-micro-v1:0）
- 変えた理由：より小さく安いモデルにしたとき、回答の質・速さ・トークン数がどう変わるかを確かめるため
- plan の差分：aws_lambda_function.chat が「updated in-place」で、環境変数 MODEL_ID だけが変わる。Plan: 0 to add, 1 to change, 0 to destroy.
- apply：Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
- 同じ質問（会話をクリアしてから「桃太郎の話を3行で教えて」）で比べた結果（どちらも初回起動）
  - 変更前（Nova Lite）：入力 11／出力 92 トークン、Duration 3009.03 ms。4 文で、指示の 3 行より長い。一部に不正確な内容がある
  - 変更後（Nova Micro）：入力 11／出力 45 トークン、Duration 2654.93 ms。1 文で短い。言い回しがやや不自然
  - どちらも stopReason は end_turn（最後まで回答した）
- 考察：Micro は出力トークンが約半分で、少し速く、単価も安い。ただし、回答が短く質がやや落ちる。この用途では、Lite のほうが向いていると判断した
- 元に戻した結果：model_id を Lite に戻して plan（0 to add, 1 to change, 0 to destroy）→ apply → 再度の plan で No changes を確認した

#### 発展1・発展2

- 未実施

## 片付け

- 片付けの状況：済み（12月14日）
  - destroy の最後の行：Destroy complete! Resources: 36 destroyed.
  - state バケットの削除：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
