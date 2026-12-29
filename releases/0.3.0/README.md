# semi-cli 0.3.0

Released **2026-12-29**. Install
[semi-cli 0.3.0 from PyPI](https://pypi.org/project/semi-cli/0.3.0/).

This is a minor version bump because it adds identity review and changes
`ontology link --apply`: high-confidence matches with mismatched or unknown
keys are held back until a person approves them, so links that applied
automatically in 0.2.0 may now need review.

## What's new

### Ontology identity review (admin-only)

`0.3.0` keeps the 0.2.0 admin-only ontology audit and adds declared-key
identity checks. Item ids are `platform:model:dataset`. Quote ids that
contain spaces. The CLI never prompts.

- `ontology link --sources sources --dry-run --json` previews candidates
  even when no ontology file exists yet. Without `--apply`, `link` is
  still a preview. Defaults include `--ontology-dir ontology/`,
  `--sources sources`, `--min-confidence high`, and
  `--mappings <ontology-dir>/mappings`. A verified preview reports
  Customer Sales Area as `high` / `mismatch` and Order Line as `high` /
  `compatible`. `result.candidates[]` keeps `concept`, `confidence`,
  `evidence`, `platforms`, and `items`. Each item includes `id`,
  `primary_key`, and `declared_key`. Each candidate also includes
  `identity` and `decision`. `identity.status` is `compatible`,
  `mismatch`, or `unknown`. `identity.reasons` values are
  `missing_declared_key`, `missing_key_field`, `missing_datatype`,
  `key_field_count`, `key_field_names`, and `key_field_types`. Each
  `identity.pairs[]` object has `left`, `right`, `status`, `reasons`,
  `left_key`, `right_key`, `count`, `unpaired_left`, `unpaired_right`,
  `type_mismatches`, `order_differs`, and `pairs`. `decision` is `null`
  when nothing is saved. Otherwise it has `action`, `reason`,
  `chosen_key`, `concept`, `stale`, `identify_by`, and `decided_at`.
  `result.decisions` lists the latest decision for pairs `link` did not
  rediscover.
- `ontology compare --left ITEM --right ITEM` compares declared keys for
  one named pair, including pairs `link` would not discover. It writes
  nothing. Defaults: `--ontology-dir ontology/`, `--sources sources`.
  Optional flags: `--json`, `-h`, `--help`. `compare --json` returns the
  candidate under `result.candidate`. Exit `0` when the comparison ran.
  Exit `2` for a bad id or missing dataset.
- `ontology link --sources sources --apply` writes compatible
  high-confidence groups. It holds back mismatched or unknown keys,
  current rejections, and stale decisions in `result.held_back`. A
  verified apply reports `applied 1 concept(s), 0 proposal(s), 1 held
  back`. `--dry-run` prints the YAML and writes nothing. `--json` prints
  the summary envelope.
- `ontology link --approve` writes one concept, its mappings, and the
  history entry. It does not apply other candidates. Required flags:
  `--concept`, at least two `--member` values, `--reason`, and `--key` or
  `--key-field`. Optional flags: `--align`, `--dry-run`, `--json`.
  `link --approve --json` returns `result.decision`, `result.gaps`, and
  `result.changed`.
- `ontology link --reject` records that one named group must not be
  consolidated. Required flags: `--concept`, at least two `--member`
  values, and `--reason`. A current rejection is not raised again unless
  a declared key changes.
- `--align LEFT.FIELD=RIGHT.FIELD` records a confirmed key-field pairing.
  `--key-field ITEM.FIELD` names fields when a member declares no key.
- `ontology map` keeps `--expression CONCEPT=DATASET.FIELD` for a
  one-field identifier. When `identify_by` has more than one
  relationship, pass repeatable
  `--identify CONCEPT.RELATIONSHIP=DATASET.FIELD`. `-i` accepts a catalog
  `.ossie.yaml` or extracted folder.

`--apply`, `--approve`, and `--reject` are mutually exclusive. Compatible
composite keys write one `referent_mappings` entry per identifying field.

### Agent skill

- [semi-ontology-link](../../.github/skills/semi-ontology-link/SKILL.md)
  reviews whether catalog datasets describe the same business concept and
  whether their declared keys can be consolidated. It previews matches,
  compares held-back pairs, asks before `ontology init`, applies
  compatible groups after one batch approval, then approves or rejects
  remaining pairs.

## Compatibility notes

- Links that `ontology link --apply` wrote automatically in 0.2.0 may now
  be held back until a person approves them.
- Choosing the coarser key can drop a field from the concept identifier.
  In the verified sales-area approval, the CRM three-field key becomes
  the identifier and SAP `SPART` is not part of that key.
- A later `--apply` keeps an approved link and holds back a current
  rejection.
- Ontology documents still use the upstream Apache Ossie root key
  `concepts`. Mapping files are still named
  `<platform>-<model>.mapping.yaml` in lowercase.
- Schema validity does not mean two catalogs describe the same grain.
  Review identity and any saved decision before treating a link as final.
