---
name: semi-convert
description: Discover, load and run semi-cli converters to import vendor semantic models into Apache Ossie (incubating) YAML or export an Apache Ossie model to a supported vendor format.
---

# Convert a semantic model

Use `semi-cli` in the workspace. If it is missing, install it from
[PyPI](https://pypi.org/project/semi-cli/) with `pipx install semi-cli`.
To test unreleased code from the repository root, use
`uv run --project cli semi-cli` instead.

1. Establish the source format, direction and destination. Check
   `semi-cli --version`, `semi-cli loaded` and `semi-cli list --json`. Check `supported` for
   `yes` (import), `export` or `yes + export`. Do not infer support just
   because a folder exists upstream.
2. If needed, use `semi-cli load NAME` for a trusted upstream converter.
   `--ref REF` chooses a revision. Run `semi-cli loaded` again to confirm the
   version and select its **loaded** ID with `NAME@ID`. On Windows, if loading
   fails on long paths, retry with a short, writable `--converters-dir`
   (for example `C:\ossie`) and reuse it for subsequent commands that accept it.
   Loading can update the shared validator. A local registration, e.g.
   `semi-cli load snowflake_table --local cli/converters/snowflake_table`,
   installs in place without fetching the spec. Select `snowflake_table@local`.
3. Match inputs: `dbt` takes `semantic_manifest.json`, `cube` a model path,
   `omni` a model folder, `snowflake_table` one schema folder of DESCRIBE JSON.
   For `microsoft` use `load microsoft --no-tom` only for BIM-only setups;
   PBIP or TMDL folders need a full load with the .NET 10 SDK. Microsoft
   conversion handles semantic models, **not report visuals**. `databricks`
   requires a compatible Metric View converter exposing `import`/`export`.
   Unreleased 0.2.0 also accepts `lakehouse`, `unity-catalog`, and `ossie`.
   `lakehouse` takes a Fabric lakehouse connection file, DESCRIBE export, or
   Ossie YAML. `unity-catalog` takes a Unity Catalog OSS export folder or
   `bundle.json`. If either converter is not loaded, `to-ossie` exits `2` and
   names the `--local` load path. `to-ossie ossie` copies documents that are
   already Ossie YAML and does not call an external converter. For a
   multi-platform audit, write each catalog to `sources/<platform>/` and do
   not rewrite those files later.
4. Choose one direction below. Use new destinations and quote paths. Only
   pass documented converter options after `--`. Never drop or force-reinstall
   a converter, or replace existing work, without permission.

## Vendor to Ossie

Preview first. Check for `would fail` and unexpected matches even on exit 0.
For example, with `dbt` loaded:

```text
semi-cli to-ossie dbt -i shop/target/semantic_manifest.json -o out --dry-run
semi-cli to-ossie dbt -i shop/target/semantic_manifest.json -o out --no-overwrite
semi-cli validate -i out/shop.ossie.yaml --format json
```

Inspect the per-model status, actual output paths and `*.report.txt`.
`--no-overwrite` may skip a model, not regenerate it. A normal import writes
one YAML document per model, not separate item files. If the user asks to
"serialize the files" or requests "serialized files", run
`extract -i out/shop.ossie.yaml -o out/shop-items` into a fresh directory.
Ask before replacing an existing extraction or using `--force`; the
`to-ossie --extract` flag replaces previous split files. To verify an
extraction, run `compile out/shop-items -o <new-temp-file>` and compare the
parsed YAML to the original document, not the raw text.

Schema validity (or a successful extract/compile comparison) does not mean
lossless vendor conversion. Read each conversion report and report the
output paths, conversion warnings, and any skipped checks.

## Ossie to vendor

Validate one **compiled** input first. Stop on any validation failure.
Export to a new **file**, not a directory. Example with `snowflake` loaded:

```text
semi-cli validate -i docs/site/orders.ossie.yaml --format json
semi-cli from-ossie snowflake -i docs/site/orders.ossie.yaml -o out/orders.yml
```

Check the exit code, stderr and resulting vendor file. If the converter rejects
the verb or spec version, compare its revision and help with the adapter before
retrying. Do not rewrite a version string to bypass incompatibility. Report
version, files, skipped checks and any conversion losses.
