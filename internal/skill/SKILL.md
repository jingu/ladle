---
name: ladle
description: Read, edit, and inspect cloud storage objects (AWS S3 s3://, Google Cloud Storage gs://, Azure Blob az://), AWS SSM Parameter Store values (ssm://), and AWS Secrets Manager secrets (sm://) with the ladle CLI. Use when the user wants to view, download, replace, or edit the metadata of an object in a cloud bucket, or to read/update a Systems Manager parameter or secret — especially non-interactively from an agent.
---

# ladle — cloud storage object editing

`ladle` is a CLI that downloads a single cloud storage object, lets you change it,
shows a diff, and uploads it back. Supported backends:

- AWS S3 — `s3://bucket/key`
- Google Cloud Storage — `gs://bucket/key`
- Azure Blob Storage — `az://container/blob`
- AWS SSM Parameter Store — `ssm:///my/param` (no bucket; the path is the parameter name — see the SSM section below)
- AWS Secrets Manager — `sm://secret/name` or `sm://secret/name#key` (see the Secrets Manager section below)

## Agent rule: always use pipe mode, never the interactive editor

Without a pipe, `ladle <uri>` opens `$EDITOR` and a TUI browser. Those require a
real terminal and **cannot** be driven by an agent. Always go through stdin/stdout.

When **reading or writing a single object's content/metadata**, redirect only one
of stdin/stdout per invocation — redirecting both is an error, because it makes the
intent (download vs upload) ambiguous. So content read and write are separate
commands. (Listings and `--versions` never read stdin, so this does not apply to
them.)

## Agent rule: never skip confirmation on your own

Writing to a bucket (upload, metadata update, version restore) overwrites real,
remote data and is hard to undo. `--yes` skips ladle's confirmation prompt, so it
means "the user has already approved **this specific write**" — not "suppress the
prompt so I don't get blocked."

- **Do not add `--yes` on your own initiative.** Only use it after the user has
  explicitly approved the change you are about to make.
- The safe default for any write is: run with `--dry-run` first, show the user the
  diff, and let the user decide. Add `--yes` only once they have agreed.
- Reads (download to stdout, `--meta` to stdout) are non-destructive — run those
  freely.

Without `--yes`, ladle reads the confirmation from `/dev/tty`, which an agent
usually cannot answer; that is by design. If a write appears to hang waiting for
confirmation, the fix is to ask the user — not to silently re-run with `--yes`.

## Read an object (download to stdout)

When stdout is not a terminal, ladle writes the object body to stdout (status
messages go to stderr, so stdout stays clean):

```bash
ladle s3://bucket/path/config.json          # capture stdout
ladle s3://bucket/path/config.json > local.json
ladle gs://bucket/path/page.html
ladle az://container/path/notes.txt
```

## List objects and buckets (to stdout)

A directory URI (trailing `/`) or a bare scheme prints a listing to stdout, one
URI per line, when stdout is not a terminal. Directory entries keep their trailing
`/`, so you can feed a line back to ladle to descend into it. (With a terminal,
the same URIs open an interactive TUI browser instead.)

```bash
ladle s3://bucket/path/        # objects + subdirectories under path/
ladle s3://                    # all buckets, as s3://<bucket>/
ladle gs://bucket/             # top-level of a GCS bucket
```

Listing is non-recursive (one level, like `ls`). To recurse, list a subdirectory
line in turn. Use `--profile` / `--account` / `--project` / `--endpoint-url` as
needed — the same backend flags as everything else.

## List an object's versions (to stdout)

`--versions` on a file URI prints its version history to stdout as tab-separated
fields, newest first: `versionID`, last-modified (RFC3339 UTC), size in bytes,
`LATEST` or `-`, `DELETE_MARKER` or `-`.

```bash
ladle --versions s3://bucket/path/config.json
# v8a1...   2026-06-01T12:00:00Z   1024   LATEST   -
# v7f2...   2026-05-20T09:30:00Z   1019   -        -
```

Restoring a version is interactive (TUI) only and cannot be driven headlessly.

## Replace an object (upload from stdin)

Pipe the new content in. ladle downloads the current object and prints a diff to
stderr. The recommended two-step flow keeps the user in control of the write:

```bash
# 1. Preview: show the diff, upload nothing. Do this first.
cat new.json | ladle --dry-run s3://bucket/path/config.json

# 2. After the user approves the diff, perform the write with --yes.
cat new.json | ladle --yes s3://bucket/path/config.json
```

- If the object does not exist, ladle creates it.
- Content-Type is auto-detected from the key's extension on upload.
- Existing object metadata is preserved.
- See "never skip confirmation on your own" above before adding `--yes`.

Add `--append` to keep the current content and add stdin after it instead of
replacing it (a missing object is still created). Same confirm-first rule applies.

```bash
echo "$(date) deployed" | ladle --append --yes s3://bucket/path/deploy.log
```

For `ssm://`, `--append` needs the current value, so appending to a SecureString
requires `--reveal`.

## Copy an object

`ladle cp` copies an object only after the source has downloaded completely. It copies the body and standard metadata (`Content-Type`, `Cache-Control`, `Content-Encoding`, `Content-Disposition`, and user metadata). It does not copy provider-specific ACLs, storage class, tags, retention settings, or encryption keys.

```bash
# Preview without changing the destination.
ladle cp --dry-run s3://source-bucket/path/config.json s3://destination-bucket/path/config.json

# Only after the user approves this specific copy.
ladle cp --yes s3://source-bucket/path/config.json s3://destination-bucket/path/config.json
```

The endpoints may use different supported object-storage schemes. `cp` does not support `ssm://`; binary content is copied but its content diff is skipped.

## Object metadata (YAML)

Read metadata as YAML:

```bash
ladle --meta s3://bucket/path/config.json            # YAML to stdout
ladle --meta s3://bucket/path/config.json > meta.yaml
```

Update metadata from YAML on stdin (same confirm-first rule as content writes —
preview with `--dry-run`, then `--yes` only after the user approves):

```bash
cat meta.yaml | ladle --meta --dry-run s3://bucket/path/config.json   # preview
cat meta.yaml | ladle --meta --yes s3://bucket/path/config.json       # after approval
```

Edit the YAML between read and write — keep the same structure ladle emits.

## AWS SSM Parameter Store (`ssm://`)

`ssm://` reads and edits Systems Manager Parameter Store values with the **same
pipe patterns** as objects. There is no bucket: everything after the scheme is
the parameter name, normalized to a single leading slash, so `ssm://my/param`
and `ssm:///my/param` mean the same parameter `/my/param`.

```bash
# Read a value (to stdout)
ladle ssm:///myapp/prod/db-url

# List a path (one level; trailing / kept on namespaces). --recursive for the whole tree
ladle ssm:///myapp/prod/
ladle ssm:///myapp/ --recursive

# Version history (tab-separated: version, mtime RFC3339 UTC, type, last-modified-by, LATEST/-)
ladle --versions ssm:///myapp/prod/db-url

# Update a value (same confirm-first rule: --dry-run to preview, then --yes after approval)
echo -n 'postgres://new/db' | ladle --dry-run ssm:///myapp/prod/db-url
echo -n 'postgres://new/db' | ladle --yes    ssm:///myapp/prod/db-url

# Create a NEW parameter (defaults to String; pass --type for others)
echo -n 's3cret' | ladle --yes --type SecureString ssm:///myapp/prod/api-token

# Set the description while writing (works on new and existing parameters)
echo -n 's3cret' | ladle --yes --description 'Fastly API key' ssm:///myapp/prod/api-token

# Parameter attributes as YAML (type, tier, keyId, description, dataType)
ladle --meta ssm:///myapp/prod/db-password
```

**SecureString safety.** Encrypted (SecureString) values are **not exposed by
default** — reading, editing, or diffing one refuses unless you pass `--reveal`.
Only add `--reveal` when the user has asked you to view/handle that secret, and
be careful: a revealed secret ends up in your output/context. A SecureString can
still be *updated* non-interactively without `--reveal` via `--yes` (which skips
the plaintext diff).

Notes: the original KMS key and attributes are preserved on write; required IAM
is `ssm:GetParameter`, `ssm:GetParametersByPath` (list/browse),
`ssm:GetParameterHistory`, `ssm:PutParameter` (+ KMS for SecureString,
`ssm:DeleteParameter` only for the interactive browser). Use
`--profile` / `--region` as for S3. Restoring a version is interactive (TUI)
only, like objects.

## AWS Secrets Manager (`sm://`)

The whole path after `sm://` is the secret name (names may contain `/`); a `#key`
fragment selects one top-level key of a JSON secret.

```bash
# Read a whole secret, or one key (string values come out without quotes)
ladle --reveal sm://prod/myapp/db
ladle --reveal sm://prod/myapp/db#DB_PASS

# List secrets under a prefix, or a secret's keys (names only; no --reveal)
ladle sm://prod/
ladle sm://prod/myapp/db#

# Version history (tab-separated: version id, created RFC3339 UTC, staging labels)
ladle --versions sm://prod/myapp/db

# Update one key or the whole secret (same confirm-first rule as objects)
printf '%s' 'new-pass' | ladle --yes sm://prod/myapp/db#DB_PASS
jq -c . new.json | ladle --yes sm://prod/myapp/db

# Create a new secret (JSON input is validated and stored compact)
printf '%s' '{"user":"app"}' | ladle --yes --description 'app DB' sm://prod/myapp/db2
```

**Every value is a secret.** Reading one, or diffing an update against an
existing value, refuses without `--reveal`; only add it when the user asked you
to handle that secret, since the value ends up in your output. Writes with
`--yes` need no `--reveal`. Stdin bytes are stored as-is (use `printf '%s'`, not
`echo`, to avoid a trailing newline) and must be valid UTF-8; JSON input must
parse — add `--plain` when a plain-text value merely starts with `{` or `[`.
`--meta` and `--append` are not supported for `sm://`.

## Useful flags

| Flag | Purpose |
|------|---------|
| `--yes`, `-y` | Skip confirmation — use only after the user approves the write |
| `--dry-run` | Show the diff but do not upload (use this to preview first) |
| `--append` | Pipe-in: append stdin to the existing value instead of replacing it |
| `--meta` | Operate on object metadata instead of content |
| `--versions` | List an object's / parameter's version history to stdout |
| `--force` | Allow editing/uploading binary content |
| `--editor` | Editor command (interactive mode only — not for agents) |
| `--reveal` | `ssm://` — decrypt and expose SecureString values (use only when the user asked) |
| `--plain` | `sm://` — store a whole-secret value as plain text, skipping the JSON check |
| `--recursive` | `ssm://` — list parameters recursively |
| `--type` | `ssm://` — type when creating a new parameter (String\|StringList\|SecureString) |
| `--description` | `ssm://` — description to set when writing a parameter; omit to keep the current one |

### Backend flags

| Flag | Backend | Purpose |
|------|---------|---------|
| `--profile` | S3, SSM | AWS named profile |
| `--region` | S3, SSM | AWS region |
| `--no-sign-request` | S3 | Unsigned (public) requests |
| `--project` | GCS | GCP project ID (for bucket listing) |
| `--account` | Azure | Storage account (or `AZURE_STORAGE_ACCOUNT`) |
| `--endpoint-url` | any | Custom endpoint (MinIO, Azurite, fake-gcs-server) |

## Authentication

- **S3**: standard AWS credential chain (env vars, `~/.aws`, `--profile`).
- **GCS**: Application Default Credentials — `gcloud auth application-default login`.
- **Azure**: storage account via `--account` or `AZURE_STORAGE_ACCOUNT`, plus Azure AD / connection credentials.

## What ladle does NOT do headlessly

- **Restoring a version**: `--versions` *lists* versions to stdout (see above),
  but restoring a chosen version is interactive (TUI) only.
- **Editing in `$EDITOR`** and the **TUI file browser**: terminal-only. Use the
  pipe and listing modes above instead.
