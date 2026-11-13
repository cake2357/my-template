# Codex CLI による PR のレビューと修正

チェックアウト済みの PR の差分に対し、`codex exec review`、指摘の修正、検証、再レビューを繰り返します。指摘がなく、すべての検証が成功すれば終了します。モデルの判断には誤りがあり得るため、指摘 0 件は不具合がないことの保証ではありません。

Python 3.13 以上、macOS または Linux、Git、認証済み Codex CLI が必要です。PR コメントと push には認証済み GitHub CLI (`gh`) と対象 PR の権限が必要です。Codex CLI 0.166.0 の `exec review`、JSONL、`--output-schema` に対応しています。モデル ID とチェックは `codex-review.toml` で利用環境に合わせてください。実行にはモデル利用料や利用枠が発生する場合があります。

## 実行

PR の番号と base は例です。対象の base と head を確認してください。スクリプトは fetch や checkout をしません。

```sh
gh auth status
codex login status
gh pr checkout 123
git fetch origin main
git status --short
uv run --locked python scripts/codex_pr_review_loop.py --base origin/main --pr 123 --publish-fixes --dry-run
uv run --locked python scripts/codex_pr_review_loop.py --base origin/main --pr 123 --publish-fixes
```

開始時に作業ツリーは未追跡ファイルを含め clean にし、PR の head ブランチをチェックアウトしてください。base を最新にしたうえで指定してください。`--dry-run` は設定と Git 状態のみ確認し、GitHub 接続、レビュー、検証、コメント、commit、push は行いません。`--pr` のみなら PR にレビューと修正の進捗をコメントし、修正は作業ツリーに残します。`--pr` を省略するとローカルのみで実行します。`--publish-fixes` には `--pr` が必要です。

`--publish-fixes` では、全チェック成功かつ再レビューで指摘 0 件になった時点で修正を 1 コミットにまとめて push し、その SHA を最終コメントに記載します。各ラウンドの途中コメントには修正が未反映である旨を記載します。修正が不要な場合はコミットしません。既存 PR の open 状態、head の名前と SHA、push 先リポジトリとリモートの head を確認し、force push は行いません。fork の場合、head リポジトリを指す remote をブランチの upstream に設定してください。

別のリポジトリを対象にする場合は、このスクリプトの絶対パスと対象リポジトリに合わせた設定を指定します。

```sh
python3 /path/to/my-template/scripts/codex_pr_review_loop.py \
  --repo /path/to/pr-checkout --config /path/to/my-template/codex-review.toml \
  --base origin/main --pr 123 --publish-fixes
```

チェックは対象リポジトリで実行します。`codex-review.toml` の `checks` を対象に合わせて編集するか、`--check 'command arguments'` を繰り返して指定してください。シェルは介さないため、パイプやリダイレクトは使えません。その他の引数は `--help` を参照してください。

## 停止条件と結果

レビューは固定した merge-base と作業ツリーの差分を対象にします。専用レビューの完了イベントと最終出力を検証した後、別の Codex 呼び出しで構造化して判定します。空の出力、異常終了、変換不備は指摘 0 件として扱わずエラーにします。レビューは read-only、修正は workspace-write で行い、モデル自身に Git や PR の変更をさせないよう指示します。Python 側も HEAD、ブランチ、index、ファイルの予期しない変更を確認します。検証コマンドや Git フックはローカル環境で実行されるため、信頼できる対象に対して使ってください。

修正回数の上限（既定 3 回）、変更なし・過去の状態への回帰、人の判断が必要な場合は停止します。チェック失敗も修正対象とし、解決しなければ成功しません。途中失敗時は変更や作成済みコミットを保持し、自動でロールバックや再 push はしません。push の通信エラー時はリモートに反映済みの可能性があるので、再実行前に確認してください。

終了コードは 0 が成功、1 が未解決の停止、2 が実行エラー、130 が中断です。実行時に表示する一時ディレクトリに `result.json`、各レビュー・修正の出力、検証ログ、PR コメント本文を保存します。公開処理を行った場合は `publication/result.json` に `preparing`、`committed`、`pushed` の段階とコミット SHA を記録します。ログにはコードやモデル出力が含まれるため、取り扱いに注意してください。CI の完了は待ちません。
