# Agents start here: semi-cli

Use this independent local CLI (**Semantic Interchange CLI**, `semi-cli`) to
move **semantic metadata**, not rows of data. It runs selected
[Apache Ossie (incubating) converters](https://github.com/apache/ossie-converters)
and uses the [Apache Ossie (incubating)](https://ossie.apache.org/) spec to
check the YAML they exchange. This repository supplies documentation, agent
skills, and community feedback for `semi-cli`. It is not affiliated with or
endorsed by the [Apache Software Foundation](https://www.apache.org/) or the
upstream Apache Ossie project.

## Install and choose a workspace

Use Python 3.11.4+. Check `semi-cli --version` first. If the command is
missing, install [semi-cli from PyPI](https://pypi.org/project/semi-cli/)
with `pipx`. No clone, GitHub sign-in, or separate `uv` install is needed.

```text
pipx install semi-cli
semi-cli --version
```

Pin the package version in reproducible jobs, for example
`pipx install semi-cli==0.1.5`.

Converters then load into `cli/converters` under the current folder unless
`semi-cli.toml` sets `converters_dir`.

```text
semi-cli loaded
semi-cli list --json
```

`loaded` reads local versions. `list` consults GitHub or its one-hour cache;
use `supported` to choose `yes` (import), `export`, or `yes + export`.
An adapter is not a guarantee that a newer upstream command still matches.
Run `semi-cli COMMAND --help` for exact arguments.

Work from the nearest parent with `semi-cli.toml` or `cli/converters`.
Elsewhere put `--converters-dir PATH` **after** each command except `extract`.
Use explicit input and output paths. Quote paths containing spaces.

## Choose a task

| User needs | Skill | What to run |
| --- | --- | --- |
| Import a vendor model or export Apache Ossie YAML | [semi-convert](.github/skills/semi-convert/SKILL.md) | `load`, `to-ossie` (`run`), `from-ossie` (`export`) |
| Serialize an Apache Ossie YAML model into separate files, or edit individual items | [semi-edit](.github/skills/semi-edit/SKILL.md) | `extract` to serialize; `validate` and `compile` to verify |
| Check YAML or diagnose errors | [semi-validate](.github/skills/semi-validate/SKILL.md) | `validate -i PATH --format json` |
| Link platform catalogs, apply Source-of-Truth rules, merge, and audit (admin-only) | this file, section below | `ontology init`, `ontology link`, `ontology sot`, `ontology merge`, `ontology audit` |
| Judge whether catalogs describe the same concept and key (0.3.0) | [semi-ontology-link](.github/skills/semi-ontology-link/SKILL.md) | `ontology link --dry-run --json`, `ontology compare`, `ontology link --approve`, `ontology link --reject`, `ontology link --apply` |

In an Ossie workflow, **"serialize the files"** or a request for **"serialized
files"** means run `semi-cli extract -i MODEL.ossie.yaml -o NEW_FOLDER`. This
keeps the original and writes a root YAML file plus separate YAML files for
items such as datasets, metrics, and relationships. `compile` does the reverse.

For imports choose `microsoft` (BIM, PBIP or TMDL folder), `dbt`
(`semantic_manifest.json`), `cube` or `omni` (model path), or register
`snowflake_table` for a folder of DESCRIBE JSON. `snowflake` is an **export**
adapter for Cortex Analyst YAML. The `databricks` adapter expects a version
with Metric View `import` and `export` verbs. 0.2.0 also registers
`lakehouse` and `unity-catalog` import adapters and a built-in `to-ossie ossie`
passthrough for documents that are already Ossie YAML. If `lakehouse` or
`unity-catalog` is not loaded, `to-ossie` exits `2` and names the `--local`
load path. Check compatibility before use.

Admin-only multi-platform audit (0.2.0 added the command group;
0.3.0 adds identity review; full access assumed; no RBAC). Convert each
platform into `sources/<platform>/`. Later ontology commands read those
files and do not rewrite them. Ontology documents use the upstream root key
`concepts`. Mapping files are named `<platform>-<model>.mapping.yaml` in
lowercase. Item ids are `platform:model:dataset`. Quote ids that contain
spaces.

0.3.0 adds identity checks, `ontology compare`, and
`ontology link --approve` / `--reject`. High-confidence matches with
mismatched or unknown keys are held back until approved, so links that
applied automatically in 0.2.0 may now need review.

```text
semi-cli to-ossie databricks -i input/databricks -o sources/databricks --extract
semi-cli to-ossie lakehouse -i input/lakehouse -o sources/lakehouse --extract
semi-cli to-ossie microsoft -i input/powerbi -o sources/powerbi --extract
semi-cli to-ossie ossie -i model.ossie.yaml -o sources/<platform> --extract
semi-cli ontology link --sources sources --dry-run --json
semi-cli ontology init --name EnterpriseOntology
semi-cli ontology link --sources sources --apply
semi-cli ontology compare --left "sap:erp:Customer Sales Area" --right crm:sales:customer_sales_area --json
semi-cli ontology link --approve --concept "Customer Sales Area" --member "sap:erp:Customer Sales Area" --member crm:sales:customer_sales_area --key crm:sales:customer_sales_area --align "sap:erp:Customer Sales Area.VKORG=crm:sales:customer_sales_area.sales_org" --align "sap:erp:Customer Sales Area.VTWEG=crm:sales:customer_sales_area.dist_channel" --align "sap:erp:Customer Sales Area.KUNNR=crm:sales:customer_sales_area.customer_id" --reason "CRM sales area is intentionally aggregated across divisions."
semi-cli ontology link --reject --concept "Ledger Account" --member finance:finance:ledger_account --member books:books:account_dim --reason "These catalogs use different account grains."
semi-cli ontology sot init
semi-cli ontology merge -i ontology/EnterpriseOntology.ontology.yaml --sot sot-rules.yaml
semi-cli ontology audit -i enterprise/Enterprise.ossie.yaml --format md -o enterprise/audit-report.md
semi-cli ontology validate ontology enterprise sources
```

Preview with `--dry-run --json` even when no ontology file exists yet.
Read `confidence` and `identity` separately. `link --json` preview
`result.candidates[]` keeps `concept`, `confidence`, `evidence`,
`platforms`, and `items`. Each item includes `id`, `primary_key`, and
`declared_key`. Each candidate also includes `identity` and `decision`.
`identity.status` is `compatible`, `mismatch`, or `unknown`.
`identity.reasons` values are `missing_declared_key`, `missing_key_field`,
`missing_datatype`, `key_field_count`, `key_field_names`, and
`key_field_types`. Each `identity.pairs[]` object has `left`, `right`,
`status`, `reasons`, `left_key`, `right_key`, `count.left`, `count.right`,
`unpaired_left`, `unpaired_right`, `type_mismatches[]`, `order_differs`,
and `pairs[]`. `decision` is `null` when nothing is saved. Otherwise it
has `action`, `reason`, `chosen_key`, `concept`, `stale`, `identify_by`,
and `decided_at`. Preview `result.decisions` lists the latest decision for
pairs `link` did not rediscover. Use `ontology compare` for a named pair
that `link` did not group. `compare --json` returns the same candidate
under `result.candidate`. Compare writes nothing. Exit `2` for a bad id
or missing dataset.

Use the saved decision before asking again. A current `reject` is skipped.
A current `approve` is already decided. `stale: true` means a declared key
changed, so raise the pair again. `decision: null` still needs review when
the pair is not a clean match. A clean match has the requested confidence,
usually `high`, spans at least two platforms, has `identity.status`
`compatible`, has no current rejection, and has no stale decision.

After one batch approval, `--apply` writes only compatible groups. It
holds back `mismatch`, `unknown`, current rejections, and stale decisions
in `result.held_back`. Each held-back item includes `decision`. A verified
apply reports `applied 1 concept(s), 0 proposal(s), 1 held back`. Then
approve or reject each problem match. `--approve` writes that one concept,
its mappings, and the history entry. `link --approve --json` returns
`result.decision`, `result.gaps`, and `result.changed`. `--reject` records
the refusal. `--approve` and `--reject` require `--concept`, at least two
`--member` values, and `--reason`. Approval also requires `--key` or
`--key-field`. Use `--align` only after the person confirms a field
pairing. `--apply`, `--approve`, and `--reject` are mutually exclusive.

`ontology map` keeps `--expression CONCEPT=DATASET.FIELD` for a one-field
identifier. When `identify_by` has more than one relationship, pass
repeatable `--identify CONCEPT.RELATIONSHIP=DATASET.FIELD`. `-i` accepts a
catalog file or extracted folder. Use `ontology add-concept`, `relate`,
`map`, `consolidate`, `check`, `set-truth`, and `sot set|show` as needed.
Ask before `ontology init`, `--apply`, `--approve`, `--reject`, `--extract`,
or replacing files. Review identity and any saved decision before treating
a link as final. Schema validity does not mean two catalogs describe the
same grain.

Load only a missing, trusted converter with `semi-cli load NAME`. This uses
the network, installs dependencies and can change the workspace's shared
spec revision. `--local PATH` registers a Python project in place and does
not fetch the spec. Select a loaded version with `NAME@VERSION`; the newest
upstream commit wins by default, not the most recent install.
After loading, run `semi-cli loaded` again to confirm the version. On Windows,
if `load` reports a path-length error, retry with a short directory you can
write to, such as `semi-cli load NAME --converters-dir C:\ossie`. Use that
directory for subsequent converter and validation commands. Microsoft PBIP
and TMDL conversion requires the .NET 10 SDK for a full load. The Microsoft
converter handles semantic models, **not report visuals**.

## Example: validate and export the included model

Run the load step if needed. Use a fresh output path. Stop on a nonzero exit.
Use `orders.ossie.yaml` from the documentation site's Quickstart, or
`docs/site/orders.ossie.yaml` in a clone. Use the actual path to the model.

```text
semi-cli load snowflake
semi-cli validate -i orders.ossie.yaml --format json
semi-cli from-ossie snowflake -i orders.ossie.yaml -o out/orders.yml
```

## Guardrails and handoff

- Respect existing edits. Get explicit approval before `drop`, `--force`,
  replacing files, `ontology init`, `ontology link --apply`,
  `ontology link --approve`, `ontology link --reject`, or
  `to-ossie --extract` (it replaces prior extractions).
  `drop NAME` removes **all** managed versions and forks of that exact name.
- `to-ossie` writes to a **folder**; `from-ossie` writes one **file**.
  Preview imports with `--dry-run`, then use `--no-overwrite`. Check for
  skipped models. A normal import writes one YAML document per model. If
  separate item files are requested, run `extract` on the generated YAML into
  a fresh folder. Ask before replacing an extraction or using `--force`.
- `to-ossie` and `compile` can leave files after failure or skip validation
  if dependencies are missing. Run `validate -i PATH --format json` and read
  the conversion report before claiming conformance. Do not validate vendor
  output as Ossie. To verify an extraction, compile it with `-o` to a new
  temporary file and compare the parsed YAML with the original document
  (not the raw text). This verifies extract/compile, not vendor fidelity.
- Exit `0` means command success, `1` means processing or validation failure,
  `2` means usage or unsupported operation. Report the selected version,
  outputs, reports, warnings, skipped checks and first actionable error with
  its file and line when available. Never claim lossless conversion based
  only on schema validity.
