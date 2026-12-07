# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- AWS Secrets Manager backend via the `sm://` scheme. The whole path is the secret name
  (names may contain `/`) and a `#key` fragment selects one top-level key of a JSON secret.
  Supports whole-secret and per-key edit (a key edit rewrites only that value, keeping the
  rest of the document byte for byte), creating secrets and adding keys, pipe in/out,
  listings (`sm://prod/`, and `sm://name#` for a secret's keys), and `--versions`. No value
  is printed without `--reveal`. Invalid JSON and non-UTF-8 input are refused rather than
  stored, and a write is refused if the secret gained a new version during the edit.
- `--plain` flag for `sm://`: store a whole-secret value as plain text, skipping the JSON
  check, for values such as a password that starts with `{`. Interactive creation also
  offers "save as plain text" when the text does not parse.
- Editing a URI that does not exist yet now creates it: the editor opens on an empty
  buffer and saving uploads the new object (`s3://`/`gs://`/`az://`) or puts the new
  parameter (`ssm://`), instead of failing with "not found". Only a genuine not-found
  falls through — a permission or network failure still aborts — and quitting the editor
  without saving creates nothing. For `ssm://` without `--type`, the parameter type is
  asked for after the editor closes (String / StringList / SecureString; `--yes` takes
  the String default), followed by an optional one-line description prompt.
- `--description` flag for `ssm://`. Unlike `--type` it applies to every write, not just
  creation, since a description can be changed after the fact; leaving it off keeps the
  current description. It is ignored (with a note) alongside `--meta`, where the YAML
  document is the authority on every attribute.
- QuickLook-style file preview in the TUI browser: press `Space` on a file to open a
  full-width, scrollable preview overlay (mouse wheel/trackpad, `↑/↓`, `C-d`/`C-u`,
  `g`/`G`; `Space`/`esc`/`q` to close). Binary files and files larger than 512KB are
  refused with a message instead of being rendered. Works for `s3://`/`gs://`/`az://`
  objects and `ssm://` parameters (SecureString values stay masked unless `--reveal`).
- Version history: the mouse wheel / trackpad scrolls the selected version's content when
  the pointer is over the right-side Preview pane; it never changes the left-side version
  selection.
- TUI browser: the mouse wheel / trackpad now moves the tree cursor through directory
  entries, with the viewport following it for directories larger than the terminal.
- `--append` flag for pipe-in: appends stdin to the existing value instead of replacing it
  (works for `s3://`/`gs://`/`az://` objects and `ssm://` parameters; a missing target is
  created). Appending to a SecureString requires `--reveal`.
- New-file creation in the TUI browser: press `n` to name a new object and open the editor on
  an empty buffer (S3-family and `ssm://`). Refuses to overwrite an existing key. For `ssm://`,
  an arrow-key type selector (String / StringList / SecureString) appears before the editor,
  defaulting to the launch `--type`, so the parameter type is chosen at creation time rather
  than remembered from a launch flag.
- Google Cloud Storage backend via the `gs://` scheme, using Application Default Credentials.
- `--project` flag (with `GOOGLE_CLOUD_PROJECT` fallback) for GCS bucket listing.
- GCS error classification, including the `ErrObjectNotExist` / `ErrBucketNotExist` sentinels
  and `googleapi.Error` HTTP status codes, in the friendly API error output.
- `gs://` URI completion in the bash/zsh/fish shell completion scripts.
- Azure Blob Storage backend via the `az://` scheme, mapping container→bucket and blob→key.
- Azure credential resolution chain: `AZURE_STORAGE_CONNECTION_STRING`, account key
  (`AZURE_STORAGE_KEY`), SAS token (`AZURE_STORAGE_SAS_TOKEN`), and Azure AD
  (`DefaultAzureCredential` / `az login`).
- `--account` flag (with `AZURE_STORAGE_ACCOUNT` fallback) for selecting the storage account.
- Azure error classification (`BlobNotFound`, `AuthenticationFailed`, `AuthorizationFailure`,
  `ServerBusy`, etc.) in the friendly API error output.
- `az://` URI completion in the bash/zsh/fish shell completion scripts.
- AWS SSM Parameter Store backend via the `ssm://` scheme (no bucket; the whole path is the
  parameter name, normalized to a single leading slash so `ssm://a/b` == `ssm:///a/b`). Supports
  read/edit, pipe in/out, listing, `--versions` history, and `--meta` attributes (type, tier,
  keyId, description, dataType).
- `--reveal` flag: SecureString values are masked/refused by default (in reads, edits, diffs, and
  the browser preview) and only exposed with `--reveal`.
- `--type` flag for choosing the type when creating a new `ssm://` parameter (defaults to `String`
  so secrets are not stored in cleartext by accident).
- `--recursive` flag for listing an `ssm://` path's whole subtree.
- TUI file browser support for `ssm://` (tree navigation, `/` filter, and the edit / metadata /
  versions / download / copy / move / delete context menu), reusing the S3 browser via an adapter.
- SSM error classification (`ParameterNotFound`) in the friendly API error output.

### Fixed
- `ssm://` now reports `✓ Created` (and `Creating ...`) when a write creates a parameter,
  instead of calling every write an update. Matches the S3-family wording.
- A missing **bucket** no longer starts a new-file flow. `NoSuchBucket` / `ContainerNotFound`
  classify as not-found just like a missing object, so a mistyped bucket used to open an
  editor and fail only at upload; the fallback now takes object-level codes only.
- `--description` alone (with the value unchanged) is no longer discarded by the no-op check.
  The pending change is also shown before the confirmation prompt, which the value diff misses.
- `--description` no longer leaks into browser actions, where it would have rewritten the
  description of whichever parameter the cursor was on.
- A mistyped answer at the `ssm://` type prompt re-asks instead of aborting; when the prompt
  genuinely cannot be answered, the value just typed is left in the temp file with a
  `Recovery:` path rather than deleted.
- The `--description` / `--meta` note is limited to the metadata write paths, instead of also
  firing on `--meta` reads and `--versions`.

### Changed
- Minimum Go version is now **1.25** (required by the Azure SDK and its `golang.org/x/*`
  dependencies). CI now tests Go 1.25 and 1.26.
- Shell completion URI handling is now scheme-generic (`s3://`, `gs://`, and `az://`) and
  forwards `--account` / `--project`; the bucket-name cache is namespaced by scheme, account,
  and project to avoid cross-provider collisions.
- The auth error hint now covers AWS, GCS, and Azure credentials.
- The permission / not-found error hints are now resource-generic (bucket / container /
  parameter) instead of S3-specific.
- Editor-based `ssm://` writes (create via `n`, and edit) strip the trailing newline the
  editor appends on save, since SSM stores values verbatim and a stray `\n` corrupts secrets
  like passwords and tokens. A note is printed when a newline is removed. Pipe-in is unaffected
  (stdin's exact bytes are kept; use `echo -n` / `printf`).
- New-file creation is now strictly create-only: a non-NotFound `HeadObject` / `Describe`
  failure (permission, throttling, network) aborts instead of being mistaken for "absent",
  and existence is re-checked just before the write to narrow the create-only race. An
  invalid `--type` now fails fast when launching the `ssm://` browser instead of being
  silently ignored.

## [1.4.0] - 2026-02-27

### Fixed
- TUI screen stacking after file edit, version restore, and download operations.
- Browser not starting scrolled to the top.
- Version view preview pane shrinking to an unusable height with few revisions.
- `runDownload` returning a success message on a file close error.

### Changed
- Operation result messages (e.g. "No changes detected", "✓ Uploaded to ...") are shown in
  the TUI with color-coded styles (green for success, red for errors).

### Documentation
- Added the version viewer two-pane demo to the README (EN/JA).

## [1.3.0] - 2026-02-27

### Added
- S3 object version history and restore: browse, preview, and restore previous versions.
  - `ladle --versions s3://bucket/file` opens the version view directly.
  - **Versions** action in the browser file context menu.
  - Two-pane layout (version list + content preview) with navigation and scrolling.
  - Restore a selected version with diff and confirmation.
  - Delete markers are displayed and cannot be restored.

### Changed
- Context menu reordered so **Versions** appears before **Delete**.

## [1.2.0] - 2026-02-27

### Added
- Shell redirect and pipe support, enabling use in pipelines and scripts without an
  interactive editor.
  - Download to a local file: `ladle s3://bucket/file > local`.
  - Upload from a local file (with diff and confirmation): `ladle s3://bucket/file < local`.
  - Export/import metadata as YAML: `ladle --meta s3://bucket/file > meta.yaml` / `< meta.yaml`.
  - Confirmation prompts read from `/dev/tty` when stdin is piped (`--yes` to skip).

## [1.1.0] - 2026-02-27

### Added
- File context menu in the browser (press `→`): Edit, Edit metadata, Download to…,
  Copy to…, Move to…, and Delete (with confirmation).
- ASCII art logo and version shown in `--help` output.

### Changed
- Improved error handling: partial files are cleaned up on download failure.
- Terminal-aware ANSI output (no escape codes when stderr is redirected).
- Better error messages when an action succeeds but the view refresh fails.

## [1.0.0] - 2026-02-26

### Added
- File editing: download, open in your editor, diff, confirm, and upload in one shot.
- Metadata editing (`--meta`): edit ContentType, CacheControl, etc. as YAML.
- TUI file browser (Bubbletea) with tree expand/collapse and vim-style `/` filter.
- Bucket listing via `ladle s3://`.
- Colored unified diff and confirmation prompt before every upload.
- Binary file detection (`--force` to override).
- Content-Type detection from file extension.
- Shell completion for bash, zsh, and fish with bucket/key Tab completion.
- Friendly AWS API error messages with actionable hints.
- `--dry-run` to show the diff without uploading.
- AWS options: `--profile`, `--region`, `--endpoint-url`, `--no-sign-request`.

## [0.1.0] - 2026-02-26

### Added
- Initial release: CLI entrypoint, core S3 file-editing implementation, CI/CD workflows,
  GoReleaser configuration, and Makefile.

[Unreleased]: https://github.com/jingu/ladle/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/jingu/ladle/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/jingu/ladle/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/jingu/ladle/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/jingu/ladle/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/jingu/ladle/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/jingu/ladle/releases/tag/v0.1.0
