# Report sections — sectioned long-form writing plugin example

For the shared edit → test → packaging check → install workflow, see the
[extension guide](https://github.com/bytedance/deer-flow/blob/v2.2.0/examples/README.md).

A compact example of a **stateful model tool**: the agent writes a 万字-scale
long report section by section with `save_section`, and a final
`section_index=999` call assembles every stored section into one markdown
document. The assembled report is returned as a tool artifact (visible in the
UI) with only a short status summary re-entering the model context, so the
full document never consumes the agent's context budget.

Assembly drops a section's leading heading when it restates the section title
(models habitually open each section with `# <title>` while the assembler
already emits `## <title>`), which otherwise produces doubled headings across
the whole report. Sections are scoped per user and per thread in the plugin's
own SQLite file — no host database or host-internal imports.

## Deployment

After version 0.1.0 is published, install it using the DeerFlow extension manager.
From `backend/`:

```sh
uv run deerflow extensions install 'deerflow-extension-report-sections==0.1.0' --yes
```

Then set the deployment-owned `config` on the registered plugin entry before
restarting Gateway. Example configuration:

```yaml
plugins:
  - use: deerflow_extension_report_sections:install
    enabled: true
    config:
      enabled: true
      storage_path: /var/lib/deerflow/report-sections.sqlite
```

The outer `enabled` controls package loading; `config.enabled` controls the
tool contribution. Mount a persistent writable directory for `storage_path`.
The file stores user section data, not deployment settings.

## Tool contract

`save_section(section_index, title, content)`:

- `section_index=0` — store the outline (passed through unwrapped on assembly).
- `1..N` — store one chapter (keep each call within roughly 1200–2000
  characters to stay inside the per-completion output budget; hard cap 24000).
- `999` with `title="__assemble__"` — assemble all stored sections into
  `report-<topic>.md`, delivered as an artifact. Assemblies over 60 KiB are
  refused with a clear status; the sections remain stored.

The tool result envelope is capped at 64 KiB by the host; this example keeps
the model-visible content to one status line and carries the document in the
artifact.

## Tests

The integration tests live in DeerFlow. From the root of this extension
checkout, run the following in a POSIX shell with Git and uv installed. This
stages your current source files, including uncommitted edits, in a temporary
DeerFlow checkout matching the release used by CI.

```sh
(
  set -eu
  extension_root="$PWD"
  scratch="$(mktemp -d)"
  trap 'rm -rf "$scratch"' EXIT
  git clone --depth 1 --branch v2.2.0 https://github.com/bytedance/deer-flow.git "$scratch/host"

  cd "$scratch/host"
  package=examples/deerflow-extension-report-sections
  git rm -rq -- "$package"
  mkdir -p "$package"
  cp -R "$extension_root/deerflow_extension_report_sections" "$package/"
  cp "$extension_root/pyproject.toml" "$extension_root/README.md" "$package/"

  uv sync --project backend --locked --group dev --python 3.12
  uv run --project backend --no-sync python -m pytest backend/tests/test_report_sections_extension.py -q
)
```

The test suite exercises source code through the DeerFlow plugin loader.
GitHub Actions also builds and installs the wheel to verify packaging.
