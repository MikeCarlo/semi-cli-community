# semi-cli 0.2.0

**Unreleased (draft).** This version is not yet published to PyPI, so there is
no package or release link yet.

## What's new

### Multi-platform sources and new adapters

- Register `lakehouse` and `unity-catalog` as import adapters. If the converter
  is not loaded, `to-ossie` exits `2` and names the `--local` load path.
- Copy documents that are already Ossie YAML with the built-in
  `to-ossie ossie` passthrough. The command writes into the output folder
  without calling an external converter.
- Convert each platform into its own `sources/<platform>/` folder. Later
  ontology steps read those files and do not rewrite them:

```text
semi-cli to-ossie databricks -i input/databricks -o sources/databricks --extract
semi-cli to-ossie lakehouse -i input/lakehouse -o sources/lakehouse --extract
semi-cli to-ossie microsoft -i input/powerbi -o sources/powerbi --extract
semi-cli to-ossie ossie -i model.ossie.yaml -o sources/<platform> --extract
```

### `semi-cli ontology` (admin-only)

`0.2.0` adds an admin-only multi-platform audit workflow. The operator is
assumed to have full access to every platform. Permissions, RBAC, and security
modeling are out of scope.

- `ontology init --name EnterpriseOntology` writes a draft ontology.
- `ontology add-concept`, `ontology relate`, and `ontology map` author
  concepts, relationships, and mapping documents.
- `ontology link --sources sources` matches datasets across
  `sources/<platform>/` strongest evidence first: physical source, normalized
  name, overlapping keys and fields, then relationships. `--apply` writes
  high-confidence concepts, mappings, and relationships. Lower-confidence
  matches go to `ontology/link-proposals.yaml`. `--min-confidence high|medium`,
  `--dry-run`, and `--json` are also available.
- `ontology consolidate` gathers mapped copies for review. `ontology check`
  lists gaps and disagreements.
- `ontology set-truth --property PATTERN --source PLATFORM` overrides the
  Source-of-Truth platform for one property.
- `ontology sot init`, `ontology sot set --property PATTERN --source PLATFORM
  [--fallback PLATFORM ...]`, and `ontology sot show [--concept NAME] [--json]`
  manage `sot-rules.yaml`. Precedence is: `set-truth` override, exact
  property, per-concept rule, attribute default, then global default.
- `ontology merge -i ontology/EnterpriseOntology.ontology.yaml --sot
  sot-rules.yaml` resolves properties by those rules and fallbacks, keeps
  expression dialects, and writes one Enterprise Ossie object with provenance
  in `OSSIE_KNOWLEDGE_CATALOG`. Optional flags: `-o`, `--strict`, `--dry-run`,
  `--json`.
- `ontology audit -i enterprise/Enterprise.ossie.yaml` writes Markdown and
  JSON reports with statuses `aligned`, `resolved_by_sot`, `fallback_used`,
  `unresolved`, `sot_missing`, `drift`, and `unmapped`. Optional flags:
  `--format md|json`, `-o`, `--strict`, `--json`.
- `ontology validate ontology enterprise sources` checks ontology, mapping,
  and semantic-model files.

## Compatibility notes

- Ontology documents use the upstream Apache Ossie root key `concepts`, not
  `ontology`.
- Mapping files are named `<platform>-<model>.mapping.yaml` in lowercase so
  `sales` and `Sales` stay distinct on case-insensitive filesystems.
- `to-ossie --extract` still replaces an earlier extraction unless
  `--no-overwrite` is used. Ask before replacing files under `sources/`.
- Schema validity does not mean a lossless conversion. Read each conversion
  report, and review `ontology/link-proposals.yaml` before treating a link
  as final.
