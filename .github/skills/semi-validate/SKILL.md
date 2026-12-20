---
name: semi-validate
description: Check an Apache Ossie (incubating) YAML file, extracted model or directory with semi-cli, diagnose invalid keys by line, and produce text or JSON conformance reports.
---

# Validate and triage Apache Ossie documents

Use `semi-cli` in the workspace. If it is missing, install it from
[PyPI](https://pypi.org/project/semi-cli/) with `pipx install semi-cli`.
To test unreleased code from the repository root, use
`uv run --project cli semi-cli` instead. Work read-only unless the user
requests fixes or reports.

1. Identify a single file, an extracted folder or a tree. Directory discovery
   searches recursively for `*.ossie.yaml`; pass an arbitrary `.yaml` file
   directly. Do not treat vendor YAML as an Ossie document. Unreleased 0.2.0
   also has `semi-cli ontology validate` for ontology, mapping, and
   semantic-model files; use that after an ontology merge, and keep using
   `semi-cli validate` for ordinary Ossie YAML.
2. Inspect `semi-cli loaded`. Validation uses `uv` and the shared
   `ossie/validation/validate.py` from the spec checkout. If absent, point
   `--converters-dir` at the correct workspace after `validate`, or arrange
   an approved upstream `semi-cli load NAME`. A local registration alone
   does not install the spec.
3. Capture exit status, stdout and stderr separately. For machine-readable
   stdout, omit `-o`. Use `--strict` when warnings should fail the check.

   ```text
   semi-cli validate -i docs/site/orders.ossie.yaml --format json
   ```

   With `-o`, stdout is human-readable and each document gets its own
   `.validation.json` object or `.validation.txt` report. Choose a new folder:

   ```text
   semi-cli validate -i out -o reports --format json --strict
   ```

4. Parse JSON stdout as an **array** of documents. Inspect `passed`, `errors`,
   `warnings` and `diagnostics`. Report severity, category, message, file,
   line, column, path and suggestion when available. Semantic locations are
   approximate and may be absent. Prefer item-file locations for split models.
5. Exit 1 can mean findings **or** a runtime error; if JSON is missing, report
   stderr rather than claiming a pass. Exit 2 means incorrect usage. Address
   YAML syntax and duplicate keys before schema and semantic findings. When
   asked to fix, confirm suggested keys fit the intent, make minimal edits,
   then rerun with the same strictness and report the before/after counts.
