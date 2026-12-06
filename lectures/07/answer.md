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

- STEP 4 の apply の最後の行：1 回目の apply の最後の行は、画面から流れて記録できなかった。2 回目の `terraform apply day7.tfplan` は `Error: Saved plan is stale` で止まった。`terraform state list` で `data.` 以外のリソースが 36 個あることを確かめ、`terraform plan` が `No changes. Your infrastructure matches the configuration.` になることを確認した。
- STEP 4 の `cloudfront_distribution_id`：`E3GHXGD3NX2RNR`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T11:52:27.929000+00:00 2026/12/06/[$LATEST]76fedd3886c2474d922c34ba0b87bf63 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:52:28.768000+00:00 2026/12/06/[$LATEST]76fedd3886c2474d922c34ba0b87bf63 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いが必要でしょうか？何か質問や話したいことがあれば、遠慮なく教えて下さいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 31, "totalTokens": 33, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:52:28.789000+00:00 2026/12/06/[$LATEST]76fedd3886c2474d922c34ba0b87bf63 REPORT RequestId: 729b95d5-7d35-49da-ad69-01d669ed878c	Duration: 2792.86 ms	Billed Duration: 3173 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 379.69 ms
```
- 気づき・疑問：2 回目の apply が `Saved plan is stale` で止まった。保存した plan だけを適用する仕組みのおかげで、読んでいない変更が反映されることはなく、`state list` と `plan` の `No changes` で、すでに 36 個が作られていると確かめられた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1
- やったこと：初回デプロイと動作確認（基礎）、`model_id` を変えて再デプロイし元に戻す（実装）、LLM の接続先を Gemini API に変える（発展1）。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：Nova Lite で「こんにちは」に回答（入力 2・出力 31 トークン、2792.86 ms。初回の呼び出し）。
  - 公開範囲：URL は誰でも開けるが、使えるのは `allowed_emails` でログインした人だけ。サインアップ不可。ログインなしの API は `HTTP/2 401`。
  - 構成：36 リソース。配信 CloudFront、画面ファイル S3、認証 Cognito、入口 API Gateway、処理 Lambda、推論 Bedrock、ログ CloudWatch Logs（ほかに state 用の S3）。
  - 月額試算：推論だけで約 0.15 ドル（2 万回／月 × 入力 2・出力 31 トークン、単価は入力 0.06・出力 0.24 ドル／100 万トークン）。ほかのサービスの料金は含めない。
- AI ツールを使った箇所と、自分で確かめた範囲：AI（Claude）は手順・用語の説明、plan の読み取り、エラーの切り分け、月額の計算、発展1 の `index.py` と `lambda.tf` に足すコードの作成。自分は準備〜STEP 5・実装・発展1 のコマンド実行（plan・apply を含む）、コードの貼り付けと修正、画面でのログインと質問、ログでのモデルと回答の確認。
- 気づき・疑問：
  - S3 はファイルを置くだけの SSD のような役割、Lambda は要求が来たときにプログラムを実行する bash のような役割だと分かった。
  - 実装では plan で差分（Lambda の 1 か所だけ）がはっきり出て、反映前に間違いを減らせると感じた。モデルの差し替えは単純だが、もっと複雑な変更ほど plan が役立つと感じた。
  - 実装で戻すときは設定を書き直して plan・apply し直した。AWS 側にすぐ戻す仕組みがあるのではと考えて AI に聞くと、Lambda のバージョンとエイリアスで向き先を前の版に変えれば数秒で戻せると分かった（自分では試していない）。
  - 発展1 では、API キーを Secrets Manager に保存し、Lambda にそのキーだけを読む権限を渡し、`index.py` で送る形と返る形を変換し、`model_id` を切り替える、という手順で接続先を変えられると分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `nova-lite` から `nova-micro` に変え、設定 1 か所の変更が plan と公開版にどう出るかを確かめた。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat` の `MODEL_ID` だけ（update in-place）。
- 変更の前後の結果（同じ質問での違い）：同じ「こんにちは」で、ログの `Using model` が lite から micro に変わった。
- 戻し方と、戻した結果：`model_id` を `nova-lite` に書き直して plan・apply した（tfvars は Git 外のため `git restore` では戻らない）。戻した後の plan は `No changes.`、`model_id` は `us.amazon.nova-lite-v1:0`。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（`generateContent`）、`gemini-3.5-flash-lite`。
- API の仕様（認証・リクエストとレスポンスの形）：認証はヘッダー `x-goog-api-key`。送る形は `contents`（役割は `user`／`model`、本文は `parts[].text`）、返る回答は `candidates[0].content.parts[0].text`、トークン数は `usageMetadata`。Bedrock（`messages`、役割 `assistant`、`output.message.content[0].text`）と形が違うため、`index.py` で送る直前に変換した。
- API キーの渡し方：AWS CLI で Secrets Manager に保存し、Terraform の state に残さないようにした。`lambda.tf` で、このシークレットだけを読む権限（別リソース）と ARN の環境変数を追加し、`index.py` が実行時に読む。
- 観測した失敗と、その原因・修正の根拠：apply 直後の 1 回目の質問は `Using model: us.amazon.nova-lite-v1:0` のままで、2 回目から `gemini-3.5-flash-lite` になった（apply の反映前に送ったため）。Gemini 側のエラー（4xx）や権限のエラーは出なかった。
- 動作の結果（Lambda のログなど）：plan は `Plan: 1 to add, 1 to change, 0 to destroy.`。ログに `Using model: gemini-3.5-flash-lite` と `Gemini response` が出て、入力 64・出力 40 トークン、`Duration: 3660.50 ms`。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：発展2 に進まないため戻していない（公開版は Gemini のまま）。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。発展1 のシークレット（`simplechat/gemini-api-key`）も `delete-secret` で削除した。
