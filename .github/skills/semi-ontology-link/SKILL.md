---
name: semi-ontology-link
description: Review whether catalog datasets describe the same business concept and whether their declared keys can be consolidated, using semi-cli ontology link, compare, approve, and reject. Always involve the user before writing a link.
---

# Review and link ontology concepts

Use `semi-cli` 0.3.0 or newer in the workspace. If it is missing, install
it from [PyPI](https://pypi.org/project/semi-cli/) with
`pipx install semi-cli`. Run `semi-cli COMMAND --help` for exact arguments.
The CLI never prompts.
A missing fact is a usage error. Show that message to the person and run
the command again with the missing flag.

This skill judges **business consequences** of consolidating concepts.
The CLI stays deterministic: it reports match confidence and declared-key
identity, then writes only what a person approved. You may suggest that
differently named key fields, such as `KUNNR` and `customer_id`, mean the
same thing. The person confirms. Never invent a key field.

Catalogs must already sit under `sources/<platform>/`. Later commands read
those files and do not rewrite them. Ask before `ontology init`, `--apply`,
`--approve`, `--reject`, or replacing files.

1. Preview every candidate. The preview works even when no ontology file
   exists yet. Without `--apply`, `link` is still a preview. Quote item ids
   that contain spaces.

   ```text
   semi-cli ontology link --sources sources --dry-run --json
   ```

   Read match `confidence` and `identity` separately. A verified preview
   can show Customer Sales Area as `high` / `mismatch` and Order Line as
   `high` / `compatible`. A missing declared key makes the group identity
   `unknown` or, with other key differences, `mismatch`. When no decision
   is saved, the preview leaves `decision` empty.

   If the person names a pair that `link` did not group, compare it:

   ```text
   semi-cli ontology compare \
     --left "sap:erp:Customer Sales Area" \
     --right finance:finance:ledger_account \
     --json
   ```

   `compare` still checks the pair. Match confidence is empty because
   `link` would not have discovered it. For a discovered mismatch, compare
   the sales-area pair:

   ```text
   semi-cli ontology compare \
     --left "sap:erp:Customer Sales Area" \
     --right crm:sales:customer_sales_area \
     --json
   ```

   That comparison reports identity `mismatch` with reasons
   `key_field_count` and `key_field_names`.

2. Use the saved decision before asking again.
   - If the latest decision is a current `reject`, skip that link. Do not
     raise it again unless a declared key changes.
   - If the latest decision is a current `approve`, the link is already
     decided. Do not ask again unless the person wants to change it.
   - After an approval, `compare --json` shows `action`, `reason`,
     `chosen_key`, `concept`, and `stale`.
   - If `stale` is true, a declared key changed. Raise the pair again and
     discuss it as a problem match.
   - If no decision is saved, the pair still needs review when it is not
     a clean match.

3. If no ontology draft exists and a write is needed, ask before running:

   ```text
   semi-cli ontology init --name EnterpriseOntology
   ```

4. Split the remaining preview into **clean** matches and **problem**
   matches. A clean match has the confidence the person asked for,
   usually `high`, spans at least two platforms, has identity
   `compatible`, has no current rejection, and has no stale decision.
   A problem match is `mismatch`, `unknown`, or a stale earlier decision.

5. Show one summary of the clean matches and ask for **one batch
   approval**. Only after that yes, write them:

   ```text
   semi-cli ontology link --sources sources --apply
   ```

   A verified apply of the sample catalogs reports
   `applied 1 concept(s), 0 proposal(s), 1 held back`. Order Line is
   written. Customer Sales Area is held back. Do not treat a held-back
   group as linked.

6. Discuss each problem match alone. Explain the business consequence in
   ordinary language. Example: both platforms appear to describe Customer
   Sales Area, but one catalog identifies a sales area with four fields
   and the other uses three. Consolidating them could collapse two
   distinct sales areas into one. Ask whether the second platform is
   intentionally aggregating across divisions.

   If key names differ, you may suggest a pairing. Wait for the person to
   confirm each pairing. Then record it with `--align`.

7. On approval, write that one link. `--approve` writes the ontology
   concept, the mappings, and the history entry. It does not apply any
   other candidate.

   ```text
   semi-cli ontology link --approve \
     --concept "Customer Sales Area" \
     --member "sap:erp:Customer Sales Area" \
     --member crm:sales:customer_sales_area \
     --key crm:sales:customer_sales_area \
     --align "sap:erp:Customer Sales Area.VKORG=crm:sales:customer_sales_area.sales_org" \
     --align "sap:erp:Customer Sales Area.VTWEG=crm:sales:customer_sales_area.dist_channel" \
     --align "sap:erp:Customer Sales Area.KUNNR=crm:sales:customer_sales_area.customer_id" \
     --reason "CRM sales area is intentionally aggregated across divisions."
   ```

   `--key` names the member whose declared key becomes the concept
   identifier. The verified approval prints `approved Customer Sales Area`.
   The CRM three-field key becomes the concept identifier. SAP `SPART` is
   not part of that key. If that choice drops a key field, say what
   consolidation will collapse.

   If a member declares no key, do not guess. Ask the person to name the
   key fields. Pass `--key` for a member that does declare a key, and
   repeat `--key-field ITEM.FIELD` for the member that does not:

   ```text
   semi-cli ontology link --approve \
     --concept "Customer Sales Area" \
     --member crm:sales:customer_sales_area \
     --member warehouse:mart:CustomerSalesArea \
     --key crm:sales:customer_sales_area \
     --key-field warehouse:mart:CustomerSalesArea.sales_org \
     --key-field warehouse:mart:CustomerSalesArea.dist_channel \
     --key-field warehouse:mart:CustomerSalesArea.customer_id \
     --reason "The warehouse extract uses these three fields as the sales-area key." \
     --json
   ```

   `--reason` is required. `--dry-run` prints the YAML and writes nothing.
   After approval, apply again so the approved link is kept.

8. On rejection, record the refusal. Do not apply that group.

   ```text
   semi-cli ontology link --reject \
     --concept "Ledger Account" \
     --member finance:finance:ledger_account \
     --member books:books:account_dim \
     --reason "These catalogs use different account grains."
   ```

   The command prints `rejected Ledger Account`. A later `--apply` holds
   that rejection back. A rejection is raised again only if a declared key
   changes.

9. After the reviewed links are written, continue with Source-of-Truth
   rules, merge, and audit only if the person asked for that workflow.
   Run `semi-cli ontology validate` on the ontology and mapping files.
   Schema validity does not mean the catalogs describe the same grain.

Stop on a nonzero exit. Report the selected command, identity status,
saved decisions, held-back groups, written files, and the first
actionable error. Never claim that two catalogs can be consolidated
safely from match confidence alone.
