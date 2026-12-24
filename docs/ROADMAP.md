# Roadmap

Content the skill doesn't cover well yet, roughly in priority order. Want to help with one? Open an ["Add UN knowledge" issue](https://github.com/sgdev279/esri-utility-network-skill/issues/new?template=add-knowledge.yml) or a PR, and mention the item.

## Content

| Priority | Topic | Why it matters | Target file |
|---|---|---|---|
| High | Full re-review of `rest-api/`, `arcpy/` and `pro-help/` against Pro 3.8 / Enterprise 12.2 pages | Only the release delta is applied so far | existing files |
| High | Gas (UPDM) and water asset group and domain codes | Esri's online dictionaries need a browser to read | `industry/02`, `industry/03` |
| Medium | Compile the .NET samples; add Kotlin and Swift versions | Samples are unverified | `native-sdk/01` |
| Medium | Run the JS editing sample against a live service | Compiled only | `js-api/07` |
| Medium | Migration follow-ups: asset package table schema in field-level detail, per-release availability of the Migration toolset, worked migration case studies | Core migration content is in `pro-help/11-*`; these are the remaining gaps | `pro-help/11-*` |

## Skill quality

| Priority | Item |
|---|---|
| High | Run the evals in `evals/evals.json` against each release and publish the pass rate |
| Medium | Optimise the trigger description with skill-creator's description optimiser |
