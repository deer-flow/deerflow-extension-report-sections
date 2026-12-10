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
the whole report. Assembly parses the opening and closing Markdown markers
once per heading, then compares the heading text ignoring whitespace. Literal
`#` characters, such as the ones in `C#` and `#42`, remain significant.
Sections are scoped per user and per thread in the plugin's own SQLite file —
no host database or host-internal imports.

## Deployment

Install the published package using the DeerFlow extension manager.
From `backend/`:

```sh
uv run deerflow extensions install 'deerflow-extension-report-sections==0.1.1' --yes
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

The integration suite lives in [`tests/`](tests/) and uses the DeerFlow host
runtime. From this extension checkout, use a separate DeerFlow v2.2.0 checkout
to provide the host dependencies:

```sh
git clone --depth 1 --branch v2.2.0 https://github.com/bytedance/deer-flow.git ../deer-flow-v2.2.0
uv sync --project ../deer-flow-v2.2.0/backend --locked --group dev --python 3.12
uv run --project ../deer-flow-v2.2.0/backend --no-sync python -m pytest tests -q
```

The tests load source from this extension checkout, including local edits.
Reuse the host checkout for subsequent test runs. The shared CI workflow also
checks wheel packaging and installed plugin registration.
