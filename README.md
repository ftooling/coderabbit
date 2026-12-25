# ftooling/coderabbit

Central organization-wide [CodeRabbit](https://docs.coderabbit.ai) baseline configuration (Schema V2) for `ftooling` repositories.

## How inheritance works

Each repository under `ftooling` contains a minimal `.coderabbit.yaml` with `inheritance: true` and repository-specific `tools` and `path_instructions`. CodeRabbit merges the repository file on top of this central configuration:

- **Objects** (`reviews.tools`, `knowledge_base`, etc.) deep-merge key by key; the child value wins.
- **Keyed arrays** (`reviews.path_instructions`, `reviews.pre_merge_checks.custom_checks`) merge by `path` or `name`; unique parent rules are preserved. Keep child `path` globs distinct from the parent globs (`.github/workflows/*.{yml,yaml}` and `scripts/**/*.sh`).
- **String arrays** (`reviews.path_filters`) union additively; child entries come first followed by unique parent entries.

## Baseline policy

- **Schema:** V2 (`https://www.coderabbit.ai/integrations/schema.v2.json`), required for central organization configurations.
- **Review profile:** `chill` (low-noise defaults; tune centrally when needed).
- **Hosted `clippy`:** disabled (`reviews.tools.clippy.enabled: false`). Rust repositories run `cargo clippy -- -D warnings` (and cross-target checks where applicable) in GitHub Actions, avoiding ephemeral sandbox dependency issues and timeouts.
- **GitHub Checks integration:** enabled so CodeRabbit considers CI status without duplicating compiler lints.
- **Pre-merge checks:**
  - `Secret and Private Infrastructure Guard` (`error`): flags credentials, tokens, private keys, internal proxy endpoints, or hardcoded user paths.
  - `English Source Language` (`warning`): enforces English source code, comments, identifiers, and commit/PR messages outside explicit localization directories.
  - `No Em-Dashes` (`warning`): prevents U+2014 em-dashes in prose, docs, and source files.
  - `SPDX Header` (`warning`): checks `.rs`, `.ts`, `.js`, `.mjs`, `.cjs`, `.vue`, `.sh`, `.ps1`, and `.py` files for the repository's SPDX license header without flagging docs, configs, assets, or lockfiles.

## Extending in a child repository

Add a thin `.coderabbit.yaml` to the repository root:

```yaml
# yaml-language-server: $schema=https://www.coderabbit.ai/integrations/schema.v2.json
inheritance: true

reviews:
  tools:
    oxc:
      enabled: true
  path_instructions:
    - path: "src/**/*.ts"
      instructions: |
        Repository-specific review guidance here.
```

Validate changes locally with the official CLI:

```bash
coderabbit config validate .coderabbit.yaml --agent
```

## License

Licensed under [AGPL-3.0-or-later](./LICENSE).
