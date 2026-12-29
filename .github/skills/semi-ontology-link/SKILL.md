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
   exists yet. Quote item ids that contain spaces.

   ```text
   semi-cli ontology link --sources sources --dry-run --json
   ```

   Read match `confidence` and `identity` separately.
   `confidence` is match strength: `high`, `medium`, or `low`.
   `identity.status` is `compatible`, `mismatch`, or `unknown`.
   Identity compares declared `primary_key` count, names, and datatypes
   only. A missing declared key is `unknown`. Non-key fields and metrics
   are out of scope. No row data is read.

   `identity.reasons` may contain:
   `missing_declared_key`, `missing_key_field`, `missing_datatype`,
   `key_field_count`, `key_field_names`, `key_field_types`.

   Each `identity.pairs[]` entry has `left`, `right`, `status`, `reasons`,
   `left_key`, `right_key`, `count`, `unpaired_left`, `unpaired_right`,
   `type_mismatches`, `order_differs`, and `pairs`. Each paired field has
   `left`, `right`, `left_datatype`, and `right_datatype`. `order_differs`
   is informational and does not by itself make a mismatch.

   Each candidate also has `decision`. When no decision is saved,
   `decision` is `null`. Otherwise it has `action` (`approve` or
   `reject`), `reason`, `chosen_key`, `concept`, and `stale`.
   `result.decisions` lists the latest decision for pairs `link` did not
   rediscover, including a stale approval.

   If the person names a pair that `link` did not group, compare it:

   ```text
   semi-cli ontology compare \
     --left "sap:erp:Customer Sales Area" \
     --right crm:sales:customer_sales_area \
     --json
   ```

   `compare --json` returns the same `identity` and `decision` fields
   under `result.candidate`.

2. Use the saved decision before asking again.
   - If `decision.action` is `reject` and `decision.stale` is `false`,
     skip that link. Do not raise it again.
   - If `decision.action` is `approve` and `decision.stale` is `false`,
     the link is already decided. Do not ask again unless the person
     wants to change it.
   - If `decision.stale` is `true`, a declared key changed. Raise the
     pair again and discuss it as a problem match.
   - If `decision` is `null`, the pair still needs review when it is not
     a clean match.

3. If no ontology draft exists and a write is needed, ask before running:

   ```text
   semi-cli ontology init --name EnterpriseOntology
   ```

4. Split the remaining preview into **clean** matches and **problem**
   matches. A clean match has the confidence the person asked for,
   usually `high`, spans at least two platforms, has
   `identity.status` `compatible`, has no current rejection, and has no
   stale decision. A problem match is `mismatch`, `unknown`, or a stale
   earlier decision.

5. Show one summary of the clean matches and ask for **one batch
   approval**. Only after that yes, write them:

   ```text
   semi-cli ontology link --sources sources --apply
   ```

   `--apply` still writes only compatible groups. It holds back
   `mismatch`, `unknown`, current rejections, and stale decisions in
   `result.held_back`. Each held-back item includes the latest
   `decision`. Do not treat a held-back group as linked.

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
   other candidate. It works for a pair `link` never discovered and for a
   pair below `--min-confidence`.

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
   identifier. If that choice drops a key field, say what consolidation
   will collapse. If the person instead keeps the finer key, say that the
   coarser catalog cannot identify rows at that grain unless it actually
   stores the missing field. The CLI records that gap and does not invent
   the missing value.

   If no member declares a `primary_key`, do not guess. Ask the person to
   name the key fields. `--key-field ITEM.FIELD` can be repeated for each
   member, in the same identifying order:

   ```text
   semi-cli ontology link --approve \
     --concept "Customer Sales Area" \
     --member "warehouse:mart:CustomerSalesArea" \
     --member crm:sales:customer_sales_area \
     --key-field "warehouse:mart:CustomerSalesArea.sales_org" \
     --key-field "warehouse:mart:CustomerSalesArea.dist_channel" \
     --key-field "warehouse:mart:CustomerSalesArea.customer_id" \
     --key-field crm:sales:customer_sales_area.sales_org \
     --key-field crm:sales:customer_sales_area.dist_channel \
     --key-field crm:sales:customer_sales_area.customer_id \
     --reason "Each catalog uses these three fields as the sales-area key."
   ```

   `--reason` is required. `--dry-run` prints the YAML and writes nothing.

8. On rejection, record the refusal. Do not apply that group.

   ```text
   semi-cli ontology link --reject \
     --concept "Customer Sales Area" \
     --member "sap:erp:Customer Sales Area" \
     --member crm:sales:customer_sales_area \
     --reason "These catalogs use different sales-area grains."
   ```

   A rejection is raised again only if a member's declared key changes
   and `decision.stale` becomes `true`.

9. After the reviewed links are written, continue with Source-of-Truth
   rules, merge, and audit only if the person asked for that workflow.
   Run `semi-cli ontology validate` on the ontology and mapping files.
   Schema validity does not mean the catalogs describe the same grain.

Stop on a nonzero exit. Report the selected command, identity status,
saved decisions, held-back groups, written files, and the first
actionable error. Never claim that two catalogs can be consolidated
safely from match confidence alone.
