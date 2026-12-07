```
  ██
  ██
  ██       _     ____   _      _____
  ██      / \   |  _ \ | |    | ____|
  ██     / _ \  | | | || |    |  _|
  ██    / ___ \ | |_| || |___ | |___
 ▄██▄  /_/   \_\|____/ |_____||_____|
██████
 ▀████▀
```

[English](README.md)

**S3 / Google Cloud Storage / Azure Blob Storage 上のファイルをターミナルから直接編集。コマンド一発。**

```bash
ladle s3://mybucket/config.json
ladle gs://mybucket/config.json
ladle az://mycontainer/config.json
```

ダウンロード、エディタで編集、差分確認、アップロード — すべてワンコマンド。
手動のダウンロード/アップロードも、Webコンソールも、スクリプトも不要。

## なぜ ladle？

- **1コマンドで編集** — `ladle s3://bucket/file` でダウンロード・編集・差分表示・アップロード
- **メタデータも同様** — `ladle --meta s3://bucket/file` でContentType、CacheControl等をYAMLで編集
- **好きなターミナルエディタで** — vim, emacs, nano — `EDITOR` 環境変数か `--editor` で指定
- **安全設計** — アップロード前にカラー差分 + 確認プロンプト
- **パイプ & リダイレクト** — シェルパイプラインやスクリプトでも自動検出で動作
- **ブラウズ & フィルタ** — vim風 `/` 検索付きインタラクティブTUIブラウザ

## 操作イメージ

### ファイルを編集

```
$ ladle s3://myapp/config.json
Downloading s3://myapp/config.json ...
Temp file: /tmp/ladle-123/config.json

  （エディタが開き、変更して保存・終了）

File: s3://myapp/config.json

--- original
+++ modified
@@ -1,3 +1,3 @@
 {
-  "debug": false,
+  "debug": true,
   "port": 8080
 }

Upload changes? [y/N]: y
Uploading to s3://myapp/config.json ...
Done.
```

### 新しいファイルを作成

存在しないキーを指定すると、空のバッファでエディタが開きます。保存すると
オブジェクトが作成されます。

```
$ ladle s3://myapp/newfile.json
s3://myapp/newfile.json does not exist — creating new file.
Temp file: /tmp/ladle-123/newfile.json

  （エディタが開き、内容を入力して保存・終了）

File: s3://myapp/newfile.json

--- empty
+++ new
@@ -1,0 +1,1 @@
+{"hello": "world"}

Create file? [y/N]: y
Creating s3://myapp/newfile.json ...
Done.
```

保存せずにエディタを終了した場合は何も作成されません。Content-Type はキーの
拡張子から判定されます。

### メタデータを編集

```
$ ladle --meta s3://myapp/index.html
Fetching metadata for s3://myapp/index.html ...

  （エディタがYAML形式で開く）

# s3://myapp/index.html
ContentType: text/html
CacheControl: max-age=3600
Metadata:
  author: alice

  （CacheControlを変更して保存・終了）

--- original
+++ modified
@@ -2,3 +2,3 @@
 ContentType: text/html
-CacheControl: max-age=3600
+CacheControl: max-age=86400
 Metadata:

Update metadata? [y/N]: y
Done.
```

メタデータの更新にはS3 CopyObject APIを使用 — ファイル本体の再アップロードは不要。

### パイプ & リダイレクト

ladle はシェルリダイレクトを検出し、パイプラインやスクリプトで使用できます — エディタ不要。

```bash
# ローカルファイルにダウンロード
ladle s3://myapp/config.json > config.json

# ローカルファイルからアップロード（差分表示・確認あり）
ladle s3://myapp/config.json < config.json

# 確認をスキップ
ladle --yes s3://myapp/config.json < config.json

# アップロードせずに差分のみ表示
ladle --dry-run s3://myapp/config.json < config.json

# メタデータをYAMLでエクスポート / インポート
ladle --meta s3://myapp/index.html > meta.yaml
ladle --meta s3://myapp/index.html < meta.yaml

# 変換して再アップロード
ladle s3://myapp/config.json | jq '.debug = true' | ladle --yes s3://myapp/config.json

# 置き換えではなく既存の値に追記（存在しなければ新規作成）
echo "$(date) deployed" | ladle --append --yes s3://myapp/deploy.log

# オブジェクト/バケットを一覧（1行1URI、ディレクトリは末尾 / 付き）。
# stdout を非TTY にするためリダイレクトかパイプを使う（端末のままだと TUI ブラウザが開く）。
ladle s3://myapp/config/ > objects.txt   # config/ 配下のオブジェクトとサブディレクトリ
ladle s3:// | grep myapp                  # 全バケットを s3://<bucket>/ として

# オブジェクトのバージョン履歴を一覧（タブ区切り: id, 更新日時, サイズ, latest, delete-marker）
ladle --versions s3://myapp/config.json > versions.tsv
```

stdout がリダイレクトされている場合、ディレクトリ URI（やスキーマのみ）は一覧を、`--versions` はバージョン履歴を出力します（対話 TUI は開きません）。

stdin がリダイレクトされている場合、確認プロンプトは `/dev/tty` から読み取ります。非インタラクティブ環境では `--yes` を使用してください。オブジェクトが存在しない場合は新規作成されます。`--append` を付けると既存の値を残したまま stdin を末尾に追記します（存在しない場合は新規作成）。

### ファイルをブラウズ

```
$ ladle s3://myapp/

      ██  _   ___  _    ____
     ██  /_\ | _ \| |  | __|
  ▄▄██▄ / _ \| | || |__| _|
  ██████_/ \_\___/|____|____|
   ▀██▀  v1.0.0

  s3://myapp

> 📁 config/
  📁 static/
  📝 index.html              2.1 KB  2026-02-19 02:08
  📝 readme.md               1.3 KB  2026-02-19 02:08
  ..

  / index▏
  ↑/↓ or wheel navigate  ←/→ collapse/expand  enter select  space preview  → menu  - up  n new  / filter  esc×2 quit
```

- `↑/↓` またはマウスホイール／トラックパッドでエントリを移動、`←/→` でディレクトリの展開/折りたたみ
- `/` でフィルタ — 展開済みツリー全体をインクリメンタル検索
- `Enter` でファイルを編集、完了後ブラウザに戻る
- ファイル上で `Space` を押すと QuickLook 風のプレビューが開く（マウスホイール／トラックパッド、`↑/↓`・`C-d`/`C-u`・`g`/`G` でスクロール、`Space`/`esc`/`q` で閉じる）。バイナリと 512KB を超えるファイルは表示しません。
- ファイル上で `→` でコンテキストメニューを開く
- `-` で上のディレクトリへ
- `n` で現在のディレクトリに新規ファイルを作成（空のバッファでエディタが開く）。`ssm://` では先に上下キーのポップアップでパラメータ型（String / StringList / SecureString）を選択し（既定は `--type`）、保存後に任意の説明を入力できます。

#### コンテキストメニュー

ファイル上で `→` を押すとコンテキストメニューが表示されます:

```
  s3://myapp

  📁 config/
  📁 static/
> 📝 index.html              2.1 KB  2026-02-19 02:08
  📝 readme.md               1.3 KB  2026-02-19 02:08
  ..

  ╭──────────────────╮
  │ index.html       │
  │ > Edit           │
  │   Edit metadata  │
  │   Download to... │
  │   Copy to...     │
  │   Move to...     │
  │   Versions       │
  │   Delete         │
  ╰──────────────────╯

  ↑/↓ navigate  enter select  esc/← close
```

| 操作 | 説明 |
|------|------|
| Edit | エディタでファイルを開く |
| Edit metadata | ContentType、CacheControl等をYAMLで編集 |
| Download to... | ローカルディレクトリにダウンロード（タブ補完対応） |
| Copy to... | 同一バケット内の別キーにコピー |
| Move to... | 同一バケット内の別キーに移動 |
| Versions | バージョン履歴を表示し、過去のバージョンに復元（S3 / GCS / Azure Blob バージョニング） |
| Delete | オブジェクトを削除（確認あり） |

### バージョン履歴

オブジェクトの過去のバージョンを表示・復元できます（バージョニングが有効である必要があります — S3 のバケットバージョニング、GCS のオブジェクトバージョニング、または Azure Blob バージョニング）。

```bash
# バージョン履歴を直接表示
ladle --versions s3://myapp/config.json
```

```
      ██  _   ___  _    ____
     ██  /_\ | _ \| |  | __|
  ▄▄██▄ / _ \| | || |__| _|
  ██████_/ \_\___/|____|____|
   ▀██▀  v1.0.0

  s3://myapp

  ╭──────────────────────────────────────╮  ╭──────────────────────────────────╮
  │ Versions: config.json                │  │ Preview                          │
  │ > aB3dE6fG7h1i  2026-02-27 10:30    │  │ {                                │
  │       812 B  (current)               │  │   "debug": true,                 │
  │   kL9mN0pQ2r3s  2026-02-26 14:15    │  │   "port": 8080,                  │
  │       795 B                          │  │   "host": "0.0.0.0"              │
  │   tU4vW5xY6z7a  2026-02-25 09:00    │  │ }                                │
  │       780 B                          │  │                                  │
  │                                      │  │                                  │
  │                                      │  │                                  │
  │                                      │  │                                  │
  ╰──────────────────────────────────────╯  ╰──────────────────────────────────╯

  ↑/↓ navigate  wheel in Preview scroll  ctrl-d/u scroll preview  enter restore  esc back  esc×2 quit
```

バージョンビューでは左側にバージョン一覧、右側にコンテンツのプレビューが表示されます。`↑/↓` でバージョンを選択し、右側の **Preview** ペイン上でマウスホイール／トラックパッド（または `Ctrl-d/Ctrl-u`）を使うとプレビューをスクロールできます。`Enter` で選択したバージョンに復元します。

ブラウザのコンテキストメニューから **Versions** を選択してアクセスすることもできます。

## SSM パラメータストア

`ssm://` は **AWS Systems Manager パラメータストア** のパラメータを、同じ「編集 → diff → 確認」フローで編集します。パラメータストアにバケットの概念はなく、スキーム以降のパス全体がパラメータ名です。先頭スラッシュ1個に正規化されるため、`ssm://myapp/db` と `ssm:///myapp/db` はどちらも `/myapp/db` を指します。

```bash
# パラメータ値をエディタで編集
ladle ssm:///myapp/prod/db-url

# パイプで読み書き（エージェント／スクリプト向け）
ladle ssm:///myapp/prod/db-url > value.txt          # 値を標準出力へ
echo -n 'postgres://new/db' | ladle --yes ssm:///myapp/prod/db-url

# エディタで新規パラメータを作成（型と説明は保存後に聞かれる。
# 説明は任意で、Enter で省略できる）
ladle ssm:///myapp/prod/api-token
# ...先に指定しておけばプロンプトは出ない
ladle --type SecureString --description 'Fastly API key' ssm:///myapp/prod/api-token

# --type と違い、--description は既存パラメータにも効く
ladle --description 'primary database URL' ssm:///myapp/prod/db-url

# パイプで新規パラメータを作成（既定は String、他の型は --type で指定）
echo -n 's3cret' | ladle --yes --type SecureString ssm:///myapp/prod/api-token

# パス一覧（ディレクトリは末尾 / 付き）。--recursive で全階層
ladle ssm:///myapp/prod/
ladle ssm:///myapp/ --recursive

# バージョン履歴（タブ区切り: version, 更新日時, type, 更新者, LATEST）
ladle --versions ssm:///myapp/prod/db-url

# パラメータ属性を YAML で（type, tier, keyId, description, dataType）
ladle --meta ssm:///myapp/prod/db-password
```

### SecureString の安全策

SecureString の値は**既定では一切露出しません**。平文を露出しうる操作（編集・値のパイプ出力・更新時の diff）は、`--reveal` を付けない限り拒否されます。

```bash
ladle --reveal ssm:///myapp/prod/db-password          # 復号して編集
ladle --reveal ssm:///myapp/prod/db-password > secret # 復号して標準出力へ
```

補足:
- 書き込み時、元の KMS キー（`keyId`）などの属性は保持されます。
- `--description` だけは例外です。`--type` と違い説明は作成後も変更できるため、新規・既存を問わず書き込みのたびに適用されます。指定しなければ現在の説明を維持します。説明を消す場合は `--meta` を使ってください（`--meta` では YAML が全属性の唯一の権威となり、`--description` は無視されます）。コマンドラインで名指ししたパラメータに対するフラグなので、URI がブラウザを開く場合は無視されます（カーソル位置の任意のパラメータを操作するため。その旨の注意書きが出ます）。
- SecureString のメタデータ編集はパラメータの再書き込みを伴う（SSM にメタデータ専用 API がない）ため、`--meta` でも `--reveal` が必要です。
- SecureString の値更新は、`--yes` で（平文の）diff を省けば `--reveal` なしでも可能です（例: `echo -n "$SECRET" | ladle --yes ssm:///myapp/prod/db-password`）。
- SecureString への `--append` は現在値を読み取って先頭に連結する必要があるため、`--yes` を付けても `--reveal` が必須です。
- **新規**パラメータへの pipe-in は、`--type`（`String` | `StringList` | `SecureString`）を指定しない限り `String` で作成します（秘密の平文保存を防止）。
- 一時ファイルは専用ディレクトリに `0600` で作成し、終了時に削除します。

**必要な IAM アクション**（パラメータ／パス ARN にスコープ可能）: `ssm:GetParameter`（読み取り）、`ssm:GetParametersByPath`（一覧・ブラウズ）、`ssm:GetParameterHistory`（メタデータ・`--versions`）、`ssm:PutParameter`（書き込み）、`ssm:DeleteParameter`（ブラウザの削除／移動）。SecureString は加えて鍵への `kms:Decrypt`/`kms:Encrypt`。

対話実行時、ディレクトリ URI は S3 と同じ TUI ブラウザを開きます（ツリー移動・`/` フィルタ・編集/メタデータ/バージョン/ダウンロード/コピー/移動/削除のコンテキストメニュー）。末尾スラッシュの無い名前空間（子はあるがそれ自体はパラメータでない）もブラウザを開くため、スラッシュを付け忘れても動作します。stdout をリダイレクト/パイプした場合は一覧を出力します。ブラウザのバージョンプレビュー枠では、`--reveal` が無い限り SecureString の値はマスクされます。

## Secrets Manager

`sm://` は **AWS Secrets Manager** のシークレットを、同じ「編集 → diff → 確認」フローで編集します。シークレット名には `/` がよく入る（`prod/myapp/db`）ため、スキーム以降のパス全体をシークレット名とし、`#key` で JSON シークレットのトップレベルのキーを 1 つ指定します。

```bash
# シークレット全体を編集。1 行の JSON は整形して開き、1 行に戻して保存する
ladle --reveal sm://prod/myapp/db

# JSON シークレットのキーを 1 つ編集（文字列の値は引用符なしで編集）
ladle --reveal sm://prod/myapp/db#DB_PASS

# キーの追加・シークレットの新規作成（既存の値を表示しないので --reveal は不要）
ladle sm://prod/myapp/db#DB_NAME
ladle --description 'Fastly API key' sm://prod/myapp/fastly

# パイプで読み書き
ladle --reveal sm://prod/myapp/db#DB_PASS > pass.txt
printf '%s' "$NEW_PASS" | ladle --yes sm://prod/myapp/db#DB_PASS

# { や [ で始まる平文の値（JSON の検査をしない）
printf '%s' "$TOKEN" | ladle --yes --plain sm://prod/myapp/token

# 一覧（名前だけなので --reveal は不要）: プレフィックス配下のシークレットと、シークレットのキー
ladle sm://prod/              # 1 階層ずつ。--recursive で全階層
ladle sm://prod/myapp/db#

# バージョン履歴（タブ区切り: version id, 作成日時 RFC3339 UTC, ステージングラベル）
ladle --versions sm://prod/myapp/db
```

補足:
- 値はすべて秘密として扱い、`--reveal` がなければ一切表示しません。既存の値の編集・パイプ出力・更新時の diff 確認は拒否し、新規作成・キー追加・`--yes` での書き込みは diff を伏せて実行します。
- JSON シークレットは正しい JSON のまま保つ必要があります。対話編集で解析エラーになると行と桁を表示し、編集し直す（入力した内容は残ります）か中止するかを選べます。パイプ入力と `--yes` ではエラーで終了します。空白だけの変更は書き込みません。
- `{` か `[` で始まる入力は JSON として検査します。JSON のように見えるだけの平文（`{abc` のようなパスワード）は `--plain` を付けるとそのまま保存します。対話でシークレットを新規作成する場合は、確認の選択肢から「平文として保存」も選べます。
- 値は正しい UTF-8 である必要があります。それ以外のバイトは、書き換えて保存せずに拒否します。
- 値を持たずに作成されたシークレット（初期バージョンなし）には、新規作成と同じ流れで最初の値を入れます。
- `#key` の編集はそのキーの値だけを書き換え、文書の他の部分はバイト単位で保ちます（1 行の文書の中の入れ子の値は 1 行に詰めます）。編集中にシークレットに新しいバージョンができた場合は、上書きせずに書き込みを拒否します（書き込み直前の確認なので、アトミックではありません）。
- 一時ファイルは平文の秘密を含むため、失敗時も含めて必ず削除します（他のバックエンドと違い、復旧用のコピーは残しません）。
- ローテーションが有効なシークレットへの書き込みでは、警告を表示します。
- バイナリシークレット（`SecretBinary`）、`--meta`、`--append`、TUI ブラウザには未対応です。対話実行時の一覧も端末に出力します。

**必要な IAM アクション:** `secretsmanager:GetSecretValue`、`secretsmanager:DescribeSecret`、`secretsmanager:PutSecretValue`、`secretsmanager:CreateSecret`（新規作成）、`secretsmanager:ListSecrets`（一覧）、`secretsmanager:ListSecretVersionIds`（`--versions`）。カスタマー管理キーを使う場合は KMS の権限も必要です。

## インストール

### Homebrew

```bash
brew install jingu/tap/ladle
```

### ソースから

```bash
go install github.com/jingu/ladle/cmd/ladle@latest
```

### GitHub Releasesから

[Releases](https://github.com/jingu/ladle/releases)からお使いのプラットフォーム用バイナリをダウンロードしてください。

## AWSオプション

```bash
ladle --profile production s3://bucket/file.html
ladle --region ap-northeast-1 s3://bucket/file.html
ladle --endpoint-url http://localhost:9000 s3://bucket/file.html   # MinIO
ladle --no-sign-request s3://public-bucket/file.html
```

## Google Cloud Storage

`gs://` スキームで Google Cloud Storage に対応しています:

```bash
ladle gs://bucket/path/to/file.html
ladle gs://bucket/path/to/                     # ファイルブラウザモード
ladle --project myproject gs://                # バケット一覧
```

認証情報は [Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/application-default-credentials) で解決されます:

1. サービスアカウントキーファイルを指す `GOOGLE_APPLICATION_CREDENTIALS`
2. `gcloud auth application-default login`
3. GCP 上で実行している場合のアタッチされたサービスアカウント（GCE, Cloud Run, GKE など）

```bash
gcloud auth application-default login
ladle gs://bucket/file.html
```

バケット一覧（`ladle gs://`）にはプロジェクトIDが必要で、`--project` または
`GOOGLE_CLOUD_PROJECT` 環境変数で指定します。公開バケットには `--no-sign-request`、
fake-gcs-server エミュレータには `--endpoint-url`（または `STORAGE_EMULATOR_HOST`）を使います。

## Azure Blob Storage

`az://` スキームで Azure Blob Storage に対応しています。コンテナがバケットに、Blob がキーに対応します:

```bash
ladle --account myaccount az://container/path/to/file.html
ladle az://container/path/to/file.html        # AZURE_STORAGE_ACCOUNT 設定時
ladle az://                                    # コンテナ一覧
```

ストレージアカウントと認証情報は次の優先順位で解決されます:

1. `AZURE_STORAGE_CONNECTION_STRING` — 接続文字列
2. アカウント名（`--account` または `AZURE_STORAGE_ACCOUNT`）+ `AZURE_STORAGE_KEY` — 共有キー
3. アカウント名 + `AZURE_STORAGE_SAS_TOKEN` — SAS トークン
4. アカウント名 + Azure AD（`DefaultAzureCredential`。例: `az login` や Managed Identity）

```bash
export AZURE_STORAGE_ACCOUNT=myaccount
export AZURE_STORAGE_KEY=...                  # または
export AZURE_STORAGE_CONNECTION_STRING=...    # または Azure AD なら `az login` のみ
ladle az://container/file.html
```

Azurite エミュレータを使う場合は `--endpoint-url` を指定します。

## フラグ一覧

| フラグ | 短縮 | 説明 |
|--------|------|------|
| `--meta` | | ファイル本体ではなくメタデータを編集 |
| `--versions` | | ファイルのバージョン履歴を表示（S3 / GCS / Azure Blob バージョニング） |
| `--editor` | | エディタコマンドを指定（環境変数より優先） |
| `--yes` | `-y` | 確認プロンプトをスキップ |
| `--dry-run` | | アップロードせずにdiffのみ表示 |
| `--force` | | バイナリファイルでも強制的に編集 |
| `--reveal` | | 秘密の値を露出（`ssm://` の SecureString を復号、`sm://` のシークレット） |
| `--recursive` | | パラメータ／シークレットを再帰的に一覧（`ssm://`、`sm://`） |
| `--plain` | | `sm://` のシークレットを JSON の検査なしに平文として保存 |
| `--type` | | 新規 `ssm://` パラメータ作成時の型（String\|StringList\|SecureString） |
| `--description` | | `ssm://` パラメータ書き込み時に設定する説明（空なら現在の説明を維持）、または `sm://` シークレット作成時の説明 |
| `--profile` | | AWS named profile |
| `--region` | | AWSリージョン |
| `--account` | | Azure ストレージアカウント名（または `AZURE_STORAGE_ACCOUNT`） |
| `--project` | | バケット一覧用の GCP プロジェクトID（または `GOOGLE_CLOUD_PROJECT`） |
| `--endpoint-url` | | カスタムエンドポイントURL（MinIO, LocalStack, Azurite, fake-gcs-server等） |
| `--no-sign-request` | | 署名なしリクエスト |
| `--install-completion` | | シェル補完スクリプトを生成 (bash\|zsh\|fish) |

## エディタの優先順位

ladle は以下の優先順位でエディタを選択します:

1. `--editor` フラグ
2. `LADLE_EDITOR` 環境変数
3. `EDITOR` 環境変数
4. `VISUAL` 環境変数
5. `vi`（フォールバック）

## シェル補完

```bash
# bash
ladle --install-completion bash >> ~/.bashrc

# zsh
ladle --install-completion zsh >> ~/.zshrc

# fish
ladle --install-completion fish > ~/.config/fish/completions/ladle.fish
```

## Agent Skill

ladle には、AI コーディングエージェントに ladle でのクラウドストレージ操作（読み取り・編集・メタデータ確認）の使い方を教える [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) が同梱されています。エージェントが非対話で扱えるよう、パイプモードを前提とした内容です。

```bash
# Claude Code 向けにインストール（ユーザーグローバル: ~/.claude/skills/ladle/SKILL.md）
ladle skill install

# カレントプロジェクトにインストール（.claude/skills/ladle/SKILL.md）
ladle skill install --project

# 既存のインストールを上書き
ladle skill install --force

# スキルを標準出力に表示
ladle skill show
```

## 今後の予定

- Cloudflare R2 (`r2://`) バックエンド
- 複数ファイルの一括編集
- `ladle compare` による2ファイルのリモートdiff

## ライセンス

MIT
