# semi-cli 0.3.0

Released **2026-12-29**. Install
[semi-cli 0.3.0 from PyPI](https://pypi.org/project/semi-cli/0.3.0/).

This is a minor version bump because it adds new features and changes the
behavior of `ontology link --apply`: high-confidence matches with mismatched
or unknown keys are now held back until approved, so links that applied
automatically in 0.2.0 may now need review.

## What's new

### Ontology identity review (admin-only)

`0.3.0` keeps the 0.2.0 admin-only ontology audit and adds declared-key
identity checks. Match `confidence` is unchanged. Identity is a separate
check of declared `primary_key` count, names, and datatypes. The name
heuristic used as match evidence is not used for identity. A missing
declared key is `unknown`. For three or more datasets, group identity is
the worst pairwise status. No row data is read.

- `ontology link --sources sources --dry-run --json` previews candidates
  even when no ontology file exists yet. Each candidate keeps `concept`,
  `confidence`, `evidence`, `platforms`, and `items`, and now also includes
  `identity` and `decision`. `identity.status` is `compatible`, `mismatch`,
  or `unknown`.
- `ontology compare --left PLATFORM:MODEL:DATASET --right
  PLATFORM:MODEL:DATASET` compares one named pair, including pairs `link`
  would not discover. It writes nothing. Exit `0` when the comparison ran.
  Exit `2` for a bad id or missing dataset. Optional flags: `--sources`,
  `--json`.
- `ontology link --sources sources --apply` writes a group only when
  confidence meets the threshold, the group spans at least two platforms,
  and identity is `compatible`, or a still-valid approval covers that exact
  member set and key fingerprint. It holds back `mismatch`, `unknown`,
  current rejections, and stale decisions in `result.held_back`. Optional
  flags: `--min-confidence high|medium`, `--dry-run`, `--json`.
- `ontology link --approve` writes one concept, its mappings, and the
  history entry. It does not apply other candidates. It works for an
  undiscovered pair and for a pair below `--min-confidence`. Required
  flags: `--concept`, at least two `--member` values, `--reason`, and
  `--key` or repeated `--key-field ITEM.FIELD`. Optional flags: `--align`,
  `--dry-run`, `--json`.
- `ontology link --reject` records a refusal. Required flags: `--concept`,
  at least two `--member` values, and `--reason`. Optional flags:
  `--dry-run`, `--json`. A rejection is raised again only if a member's
  declared key changes.
- `--align ITEM.FIELD=ITEM.FIELD` records a confirmed pairing when key
  names differ. `--key-field ITEM.FIELD` names key fields when no member
  declares a `primary_key`. Repeat `--key-field` for each member, in the
  same identifying order. The CLI never invents key fields.
- `ontology map` keeps `--expression CONCEPT=DATASET.FIELD` for a
  one-field identifier. When `identify_by` has more than one name, pass
  repeatable `--identify CONCEPT.RELATIONSHIP=DATASET.FIELD`.

`--apply`, `--approve`, and `--reject` are mutually exclusive. Approval
requires the chosen key and a reason. Both are saved on the ontology under
`annotations.OSSIE_KNOWLEDGE_CATALOG.link_decisions`. Compatible
single-field keys still use the `id` relationship. Compatible composite
keys write every identifying relationship and one `referent_mappings`
entry per key field.

### Agent skill

- [semi-ontology-link](../../.github/skills/semi-ontology-link/SKILL.md)
  reviews whether catalog datasets describe the same business concept and
  whether their declared keys can be consolidated. It previews matches,
  reads identity and saved decisions, asks before `ontology init`, applies
  clean compatible groups after one batch approval, then approves or
  rejects remaining pairs.

## Compatibility notes

- Links that `ontology link --apply` wrote automatically in 0.2.0 may now
  stay in `result.held_back` until a person approves them.
- Choosing the coarser key can collapse distinct finer-grain rows.
  Choosing the finer key records a gap when another catalog lacks a key
  field. The CLI does not invent that field.
- A later bulk `--apply` keeps previously approved links, including other
  links in the same mapping file, and keeps the concept name chosen at
  approval.
- `--apply` honors only the latest decision for each member set.
- Ontology documents still use the upstream Apache Ossie root key
  `concepts`. Mapping files are still named
  `<platform>-<model>.mapping.yaml` in lowercase.
- Schema validity does not mean two catalogs describe the same grain.
  Review identity and any saved decision before treating a link as final.
