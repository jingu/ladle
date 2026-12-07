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

[日本語](README.ja.md)

**Edit S3, Google Cloud Storage, and Azure Blob Storage files directly from your terminal. One command.**

```bash
ladle s3://mybucket/config.json
ladle gs://mybucket/config.json
ladle az://mycontainer/config.json
```

Download, edit in your favorite editor, diff, confirm, upload — all in one shot.
No manual download/upload, no web console, no scripts.

## Why ladle?

- **One command to edit** — `ladle s3://bucket/file` opens, edits, diffs, and uploads
- **Metadata too** — `ladle --meta s3://bucket/file` edits ContentType, CacheControl, etc. as YAML
- **Any terminal editor** — vim, emacs, nano — set `EDITOR` or `--editor`
- **Safe by default** — colored diff + confirmation before every upload
- **Pipe & redirect** — works in shell pipelines and scripts with auto-detection
- **Browse & filter** — interactive TUI browser with vim-style `/` search

## Quick Examples

### Edit a file

```
$ ladle s3://myapp/config.json
Downloading s3://myapp/config.json ...
Temp file: /tmp/ladle-123/config.json

  (your editor opens, you make changes, save and close)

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

### Create a new file

Point ladle at a key that does not exist yet and the editor opens on an empty
buffer; saving creates the object.

```
$ ladle s3://myapp/newfile.json
s3://myapp/newfile.json does not exist — creating new file.
Temp file: /tmp/ladle-123/newfile.json

  (your editor opens, you type the content, save and close)

File: s3://myapp/newfile.json

--- empty
+++ new
@@ -1,0 +1,1 @@
+{"hello": "world"}

Create file? [y/N]: y
Creating s3://myapp/newfile.json ...
Done.
```

Quitting the editor without saving creates nothing. Content-Type is detected
from the key's extension.

### Edit metadata

```
$ ladle --meta s3://myapp/index.html
Fetching metadata for s3://myapp/index.html ...

  (editor opens with YAML)

# s3://myapp/index.html
ContentType: text/html
CacheControl: max-age=3600
Metadata:
  author: alice

  (change CacheControl, save and close)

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

Metadata updates use the S3 CopyObject API — no re-upload of file content.

### Pipe & Redirect

ladle detects shell redirection so you can use it in pipelines and scripts — no interactive editor needed.

```bash
# Download to local file
ladle s3://myapp/config.json > config.json

# Upload from local file (shows diff, asks confirmation)
ladle s3://myapp/config.json < config.json

# Skip confirmation
ladle --yes s3://myapp/config.json < config.json

# Preview changes without uploading
ladle --dry-run s3://myapp/config.json < config.json

# Export / import metadata as YAML
ladle --meta s3://myapp/index.html > meta.yaml
ladle --meta s3://myapp/index.html < meta.yaml

# Transform and re-upload
ladle s3://myapp/config.json | jq '.debug = true' | ladle --yes s3://myapp/config.json

# Append to the existing value instead of replacing it (creates the object if missing)
echo "$(date) deployed" | ladle --append --yes s3://myapp/deploy.log

# List objects/buckets (one URI per line; directories keep trailing /).
# Redirect or pipe so stdout is non-TTY — a bare terminal opens the TUI browser instead.
ladle s3://myapp/config/ > objects.txt   # objects + subdirectories under config/
ladle s3:// | grep myapp                  # all buckets, as s3://<bucket>/

# List an object's versions (tab-separated: id, modified, size, latest, delete-marker)
ladle --versions s3://myapp/config.json > versions.tsv
```

When stdout is redirected, a directory URI (or bare scheme) prints a listing and `--versions` prints version history, instead of opening the interactive TUI.

When stdin is redirected, confirmation reads from `/dev/tty`. Use `--yes` to skip in non-interactive environments. If the object doesn't exist yet, stdin upload creates it as a new object. Add `--append` to keep the existing value and add stdin after it (a missing object is still created).

### Copy objects

`ladle cp` downloads the source completely before it changes the destination. It copies the body and standard metadata (`Content-Type`, `Cache-Control`, `Content-Encoding`, `Content-Disposition`, and user metadata). Provider-specific settings such as ACLs, storage class, tags, retention settings, and encryption keys are not copied.

```bash
# Preview content and metadata differences without writing
ladle cp --dry-run s3://myapp-source/config.json s3://myapp-destination/config.json

# Copy after approval
ladle cp --yes s3://myapp-source/config.json s3://myapp-destination/config.json
```

The source and destination may use different supported object-storage providers. Binary content is copied but its content diff is skipped. `cp` does not support `ssm://` parameters.

### Browse files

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

- `↑/↓` or the mouse wheel / trackpad to navigate entries; `←/→` expand/collapse directories
- `/` to filter — incremental search across expanded tree
- `Enter` to edit a file, then return to the browser
- `Space` on a file to open a QuickLook-style preview (scroll with the mouse wheel or trackpad, `↑/↓`, `C-d`/`C-u`, `g`/`G`; `Space`/`esc`/`q` to close). Binary files and files over 512KB are not rendered.
- `→` on a file to open the context menu
- `-` to go up a directory
- `n` to create a new file in the current directory (opens your editor on an empty buffer). For `ssm://`, an arrow-key popup lets you pick the parameter type (String / StringList / SecureString) first, defaulting to `--type`, and an optional description is asked for after you save.

#### Context menu

Press `→` on a file to open the context menu:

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

| Action | Description |
|--------|-------------|
| Edit | Open the file in your editor |
| Edit metadata | Edit ContentType, CacheControl, etc. as YAML |
| Download to... | Download to a local directory (tab completion supported) |
| Copy to... | Copy to another key in the same bucket |
| Move to... | Move to another key in the same bucket |
| Versions | View version history and restore a previous version (S3 / GCS / Azure Blob versioning) |
| Delete | Delete the object (with confirmation) |

### Version history

View and restore previous versions of objects (requires versioning enabled — S3 bucket versioning, GCS object versioning, or Azure Blob versioning).

```bash
# Open version history directly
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

The version view shows a list of versions on the left with a content preview on the right. Use `↑/↓` to navigate versions, the mouse wheel or trackpad over the **Preview** pane (or `Ctrl-d/Ctrl-u`) to scroll it, and `Enter` to restore a selected version.

You can also access version history from the browser's context menu by selecting **Versions** on any file.

## SSM Parameter Store

`ssm://` edits **AWS Systems Manager Parameter Store** parameters with the same
edit → diff → confirm flow. Parameter Store has no buckets: the whole path after
the scheme is the parameter name, normalized to a single leading slash, so
`ssm://myapp/db` and `ssm:///myapp/db` both mean `/myapp/db`.

```bash
# Edit a parameter value in your editor
ladle ssm:///myapp/prod/db-url

# Read / write via pipes (agent- and script-friendly)
ladle ssm:///myapp/prod/db-url > value.txt          # read value to stdout
echo -n 'postgres://new/db' | ladle --yes ssm:///myapp/prod/db-url

# Create a new parameter in your editor — type and description are asked for
# after you save (the description is optional; press enter to skip)
ladle ssm:///myapp/prod/api-token
# ...or supply them up front, skipping the prompts
ladle --type SecureString --description 'Fastly API key' ssm:///myapp/prod/api-token

# --description also applies to an existing parameter, unlike --type
ladle --description 'primary database URL' ssm:///myapp/prod/db-url

# Create a new parameter from a pipe (defaults to String; use --type for others)
echo -n 's3cret' | ladle --yes --type SecureString ssm:///myapp/prod/api-token

# List a path (directories keep a trailing slash); --recursive for the whole tree
ladle ssm:///myapp/prod/
ladle ssm:///myapp/ --recursive

# Version history (tab-separated: version, mtime, type, modified-by, LATEST)
ladle --versions ssm:///myapp/prod/db-url

# Parameter attributes as YAML (type, tier, keyId, description, dataType)
ladle --meta ssm:///myapp/prod/db-password
ladle --meta ssm:///myapp/prod/db-password > meta.yaml
```

### SecureString safety

SecureString values are **never exposed by default**. Any operation that would
reveal plaintext — editing, piping the value out, or diffing an update — refuses
unless you pass `--reveal`:

```bash
ladle --reveal ssm:///myapp/prod/db-password          # decrypt and edit
ladle --reveal ssm:///myapp/prod/db-password > secret # decrypt to stdout
```

Notes:
- On write, the original KMS key (`keyId`) and other attributes are preserved.
- `--description` is the exception: unlike `--type`, a description can be changed
  after creation, so the flag applies to every write, new or existing. Leaving it
  off keeps the current description; clearing one goes through `--meta`, where the
  YAML is the authority on every attribute (and `--description` is ignored). It names
  the parameter on the command line, so it is ignored (with a note) when the URI opens
  the browser, which acts on whichever parameter the cursor is on.
- Editing a SecureString's metadata re-writes the parameter (SSM has no
  metadata-only API), so `--meta` on a SecureString also needs `--reveal`.
- A SecureString value can still be updated non-interactively without `--reveal`
  by using `--yes`, which skips the (plaintext) diff
  (e.g. `echo -n "$SECRET" | ladle --yes ssm:///myapp/prod/db-password`).
- `--append` to a SecureString always needs `--reveal` (it must read the current
  value to prepend it), even with `--yes`.
- Piping into a **new** parameter creates a `String` unless you pass `--type`
  (`String` | `StringList` | `SecureString`), so secrets aren't stored in
  cleartext by accident.
- Temp files are created `0600` in a private directory and removed on exit.

**Required IAM actions** (scopable to the parameter / path ARN):
`ssm:GetParameter` (read), `ssm:GetParametersByPath` (list & browse),
`ssm:GetParameterHistory` (metadata & `--versions`), `ssm:PutParameter` (write),
and `ssm:DeleteParameter` (browser delete / move); plus `kms:Decrypt` /
`kms:Encrypt` on the key for SecureString.

Interactive directory URIs open the same TUI browser as S3 (tree navigation,
`/` filter, and a context menu for edit / metadata / versions / download /
copy / move / delete). A name that is actually a namespace (has children but is
not itself a parameter) opens the browser too, so a missing trailing slash still
works. When stdout is redirected/piped, a listing is printed instead. In the
browser, SecureString values are masked in the version-preview pane unless
`--reveal` is set.

## Secrets Manager

`sm://` edits **AWS Secrets Manager** secrets with the same edit → diff → confirm
flow. Secret names often contain `/` (`prod/myapp/db`), so the whole path after
the scheme is the secret name, and a `#key` fragment selects one top-level key of
a JSON secret.

```bash
# Edit the whole secret. A compact JSON secret opens indented and is written back compact.
ladle --reveal sm://prod/myapp/db

# Edit one key of a JSON secret (a string value is edited without its quotes)
ladle --reveal sm://prod/myapp/db#DB_PASS

# Add a key, or create a new secret, in your editor (no --reveal needed: nothing existing is shown)
ladle sm://prod/myapp/db#DB_NAME
ladle --description 'Fastly API key' sm://prod/myapp/fastly

# Read / write via pipes
ladle --reveal sm://prod/myapp/db#DB_PASS > pass.txt
printf '%s' "$NEW_PASS" | ladle --yes sm://prod/myapp/db#DB_PASS

# A plain-text value that starts with { or [ (skip the JSON check)
printf '%s' "$TOKEN" | ladle --yes --plain sm://prod/myapp/token

# Listings (names only, no --reveal): secrets under a prefix, and a secret's keys
ladle sm://prod/              # one level; --recursive for every name
ladle sm://prod/myapp/db#

# Version history (tab-separated: version id, created RFC3339 UTC, staging labels)
ladle --versions sm://prod/myapp/db
```

Notes:
- Every value is a secret, and without `--reveal` none is printed: editing,
  piping a value out, and reviewing an update to an existing value refuse, while
  creating a secret, adding a key, and `--yes` writes go ahead with the diff hidden.
- A JSON secret must stay valid JSON. After an interactive edit, a parse error
  shows its line and column and asks whether to edit again (your text is kept) or
  abort; pipe-in and `--yes` fail instead. Whitespace-only changes are not written.
- Input starting with `{` or `[` is checked as JSON. For a plain-text value that
  only looks like JSON (a password such as `{abc`), pass `--plain` to store it as
  given; when creating a secret interactively, the prompt also offers "save as
  plain text".
- Values must be valid UTF-8; other bytes are refused rather than stored altered.
- A secret that exists without a value (created with no initial version) gets
  its first value as a new version, the same as creating one.
- A `#key` edit rewrites only that key's value; everything else in the document is
  kept byte for byte (a nested value is compacted in a compact document). If the
  secret gains a new version while you edit, the write is refused instead of
  overwriting that change (checked just before writing, so not atomic).
- Temp files hold plaintext secrets, so they are removed on every exit, including
  failures (unlike other backends, there is no recovery copy).
- A warning is shown before writing a secret with rotation enabled.
- Binary secrets (`SecretBinary`), `--meta`, `--append`, and the TUI browser are not
  supported yet; interactive listings print to the terminal.

**Required IAM actions:** `secretsmanager:GetSecretValue`, `secretsmanager:DescribeSecret`,
`secretsmanager:PutSecretValue`, `secretsmanager:CreateSecret` (new secrets),
`secretsmanager:ListSecrets` (listings), `secretsmanager:ListSecretVersionIds` (`--versions`),
plus KMS for a customer-managed key.

## Installation

### Homebrew

```bash
brew install jingu/tap/ladle
```

### From source

```bash
go install github.com/jingu/ladle/cmd/ladle@latest
```

### From GitHub Releases

Download the binary for your platform from [Releases](https://github.com/jingu/ladle/releases).

## AWS Options

```bash
ladle --profile production s3://bucket/file.html
ladle --region ap-northeast-1 s3://bucket/file.html
ladle --endpoint-url http://localhost:9000 s3://bucket/file.html   # MinIO
ladle --no-sign-request s3://public-bucket/file.html
```

## Google Cloud Storage

ladle supports Google Cloud Storage via the `gs://` scheme:

```bash
ladle gs://bucket/path/to/file.html
ladle gs://bucket/path/to/                     # file browser mode
ladle --project myproject gs://                # list buckets
```

Credentials are resolved via [Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/application-default-credentials):

1. `GOOGLE_APPLICATION_CREDENTIALS` pointing at a service account key file
2. `gcloud auth application-default login`
3. the attached service account when running on GCP (GCE, Cloud Run, GKE, etc.)

```bash
gcloud auth application-default login
ladle gs://bucket/file.html
```

Listing buckets (`ladle gs://`) requires a project ID, set via `--project` or the
`GOOGLE_CLOUD_PROJECT` environment variable. Use `--no-sign-request` for public
buckets, and `--endpoint-url` (or `STORAGE_EMULATOR_HOST`) to target the
fake-gcs-server emulator.

## Azure Blob Storage

ladle supports Azure Blob Storage via the `az://` scheme, where the container
maps to the bucket and the blob maps to the key:

```bash
ladle --account myaccount az://container/path/to/file.html
ladle az://container/path/to/file.html        # with AZURE_STORAGE_ACCOUNT set
ladle az://                                    # list containers
```

The storage account and credentials are resolved in this priority order:

1. `AZURE_STORAGE_CONNECTION_STRING` — full connection string
2. account name (`--account` or `AZURE_STORAGE_ACCOUNT`) + `AZURE_STORAGE_KEY` — shared key
3. account name + `AZURE_STORAGE_SAS_TOKEN` — SAS token
4. account name + Azure AD (`DefaultAzureCredential`, e.g. `az login` or Managed Identity)

```bash
export AZURE_STORAGE_ACCOUNT=myaccount
export AZURE_STORAGE_KEY=...                  # or
export AZURE_STORAGE_CONNECTION_STRING=...    # or just `az login` for Azure AD
ladle az://container/file.html
```

Use `--endpoint-url` to target the Azurite emulator.

## Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--meta` | | Edit object metadata instead of file content |
| `--versions` | | Show version history for a file (S3 / GCS / Azure Blob versioning) |
| `--editor` | | Editor command (overrides env vars) |
| `--yes` | `-y` | Skip confirmation prompt |
| `--dry-run` | | Show diff without uploading |
| `--force` | | Force editing of binary files |
| `--reveal` | | Expose secret values: decrypt SecureString (`ssm://`), show any secret (`sm://`) |
| `--recursive` | | List parameters / secrets recursively (`ssm://`, `sm://`) |
| `--plain` | | Store an `sm://` secret as plain text, skipping the JSON check |
| `--type` | | Type when creating a new `ssm://` parameter (String\|StringList\|SecureString) |
| `--description` | | Description to set when writing an `ssm://` parameter (empty keeps the current one) or creating an `sm://` secret |
| `--profile` | | AWS named profile |
| `--region` | | AWS region |
| `--account` | | Azure storage account name (or `AZURE_STORAGE_ACCOUNT`) |
| `--project` | | GCP project ID for bucket listing (or `GOOGLE_CLOUD_PROJECT`) |
| `--endpoint-url` | | Custom endpoint URL (MinIO, LocalStack, Azurite, fake-gcs-server, etc.) |
| `--no-sign-request` | | Do not sign requests |
| `--install-completion` | | Generate shell completion script (bash\|zsh\|fish) |

## Editor Resolution

ladle selects an editor in this order:

1. `--editor` flag
2. `LADLE_EDITOR` environment variable
3. `EDITOR` environment variable
4. `VISUAL` environment variable
5. `vi` (fallback)

## Shell Completion

```bash
# bash
ladle --install-completion bash >> ~/.bashrc

# zsh
ladle --install-completion zsh >> ~/.zshrc

# fish
ladle --install-completion fish > ~/.config/fish/completions/ladle.fish
```

## Agent Skill

ladle ships an [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) that teaches AI coding agents how to read, edit, and inspect cloud storage objects with ladle (using pipe mode so it works non-interactively).

```bash
# Install for Claude Code (user-global: ~/.claude/skills/ladle/SKILL.md)
ladle skill install

# Install into the current project (.claude/skills/ladle/SKILL.md)
ladle skill install --project

# Overwrite an existing install
ladle skill install --force

# Print the skill to stdout
ladle skill show
```

## Future Plans

- Cloudflare R2 (`r2://`) backend
- Multi-file batch editing
- `ladle compare` for diffing two remote files

## License

MIT
