# semi-cli Project

**semi-cli** (Semantic Interchange CLI) is an independent CLI that imports
vendor semantic models into
[Apache Ossie (incubating)](https://ossie.apache.org/) YAML and exports Apache
Ossie models to supported vendor formats. It moves model metadata, not data
rows. This repository hosts the [documentation site](https://semi-cli.tips/),
public [release notes](releases/README.md), and community feedback, not the
CLI source.

## Get started

Install from [PyPI](https://pypi.org/project/semi-cli/) with
[pipx](https://pipx.pypa.io/stable/installation/) and Python 3.11.4 or newer
on Windows, macOS, or Linux. No source checkout, GitHub sign-in, or separate
`uv` installation is required.

For missing `pipx` or Microsoft Store Python installation errors, see
[installation troubleshooting](https://semi-cli.tips/#troubleshooting).

Follow these steps in order:

1. **Install the CLI.**

   ```text
   pipx install semi-cli
   semi-cli --version
   ```

2. **Download the sample model.** Save
   [`orders.ossie.yaml`](https://semi-cli.tips/orders.ossie.yaml) in your
   working folder. Validate won't work without this file.

   ```text
   curl -LO https://semi-cli.tips/orders.ossie.yaml
   ```

3. **Load a converter, then validate.** Loading also fetches the Apache Ossie
   spec.

   ```text
   semi-cli load snowflake
   semi-cli validate -i orders.ossie.yaml
   ```

   You should see `PASSED: orders.ossie.yaml (0 error(s), 0 warning(s))`.

4. **Export to Snowflake Cortex Analyst YAML (optional).** No Snowflake account
   needed.

   ```text
   semi-cli from-ossie snowflake -i orders.ossie.yaml -o out/orders.yml
   ```

   Open `out/orders.yml` and look for the `orders` table and `revenue` metric.

To upgrade an existing PyPI install, run `pipx upgrade semi-cli`.

## Converters and agent workflows

- **Import adapters:** Microsoft, dbt, Cube, Omni, and Databricks.
  **Export adapters:** Snowflake and Databricks. 0.2.0 also
  registers `lakehouse` and `unity-catalog` import adapters and a built-in
  `to-ossie ossie` passthrough for documents that are already Ossie YAML.
  If `lakehouse` or `unity-catalog` is not loaded, `to-ossie` exits `2` and
  names the `--local` load path. Run `semi-cli list --json` to check
  direction support and `semi-cli loaded` to confirm local versions.
  Adapter compatibility can vary with the upstream revision.
- **Ontology audit (0.2.0, admin-only):** Convert each platform
  into `sources/<platform>/`, then run `ontology init`, `ontology link
  --apply`, `ontology sot`, `ontology merge`, `ontology audit`, and
  `ontology validate`. Ontology files use the root key `concepts`.
  Permissions, RBAC, and security modeling are out of scope. See the
  [ontology workflow](https://semi-cli.tips/#ontology-workflow) and the
  [0.2.0 release notes](releases/0.2.0/README.md).
- **Ontology identity review (0.3.0):** After catalogs sit in
  `sources/<platform>/`, preview with `ontology link --sources sources
  --dry-run --json`. Read match `confidence` and declared-key `identity`
  separately. Ask before `ontology init`, then apply compatible groups
  with `ontology link --apply`. High-confidence matches with mismatched
  or unknown keys are held back until approved. Compare a held-back pair
  with `ontology compare`, then record it with `ontology link --approve`
  or `ontology link --reject`. Ask before `--apply`, `--approve`,
  `--reject`, or replacing files. Schema validity does not mean two
  catalogs describe the same grain. See the
  [ontology workflow](https://semi-cli.tips/#ontology-workflow), the
  [0.3.0 release notes](releases/0.3.0/README.md), and the
  [semi-ontology-link skill](.github/skills/semi-ontology-link/SKILL.md).
- **Microsoft:** BIM imports can use `load microsoft --no-tom`. PBIP and
  TMDL imports need a full load and the .NET 10 SDK. Conversion handles
  semantic models, not report visuals.
- **Validate and review:** Run `validate --format json` and read each
  conversion report. Schema validity does not guarantee a lossless conversion.
  To serialize one model into separate item YAML files, use `semi-cli extract`.
  The [split-files guide](https://semi-cli.tips/#extract-workflow) shows the
  folder layout and `to-ossie --extract`.

See the [command reference](https://semi-cli.tips/#commands),
[CLI reference](https://semi-cli.tips/cli-reference/),
[Apache Ossie overview](https://semi-cli.tips/apache-ossie/),
[Unity Catalog notes](https://semi-cli.tips/unity-catalog-to-power-bi/),
and [agent instructions](https://semi-cli.tips/AGENTS.md) for the full workflows.

## Join the community

We want your feedback. It decides what gets fixed and built next, and we
review it every week.

- **Ask questions and discuss ideas:** Visit
  [GitHub Discussions](https://github.com/MikeCarlo/semi-cli-community/discussions)
  to share your experience or talk through a feature idea.
- **Report a bug or request a feature:** Check
  [existing issues](https://github.com/MikeCarlo/semi-cli-community/issues)
  first, then [open an issue](https://github.com/MikeCarlo/semi-cli-community/issues/new)
  if needed.

You'll need a GitHub account to participate. When reporting a problem, include
your operating system, semi-cli version, steps to reproduce it, and what you
expected and observed. Remove credentials and other sensitive information
from anything you share.

## Maintain the site

Edit the [guide](docs/site/index.html), the answer pages under
`docs/site/apache-ossie/`, `docs/site/unity-catalog-to-power-bi/`, and
`docs/site/cli-reference/`, the [agent instructions](AGENTS.md),
or the [agent skills](.github/skills/), including
[semi-ontology-link](.github/skills/semi-ontology-link/SKILL.md).
Open the HTML file locally to preview the guide; the
[Pages workflow](.github/workflows/pages.yml) stages the linked downloads,
shared stylesheet, and answer pages alongside it.

GitHub Pages uses **GitHub Actions** as its source. Site changes on `main`
deploy automatically, or you can run **Publish documentation** from the
Actions tab. The Pages custom domain is `semi-cli.tips`.

The live guide records anonymous interaction events with Microsoft Clarity
(project `ztrlcli1l0`). Outbound links include UTM parameters so referral
traffic from `semi-cli.tips` can be identified.

## Trademarks and affiliation

`semi-cli` and `semi-cli.tips` are an independent, third-party project and are
not affiliated with, endorsed by, or sponsored by the
[Apache Software Foundation](https://www.apache.org/) or the
[Apache Ossie](https://ossie.apache.org/) project.

Apache®, [Apache Ossie](https://ossie.apache.org/) (incubating), and Ossie™
are either registered trademarks or trademarks of the
[Apache Software Foundation](https://www.apache.org/) in the United States
and/or other countries.
