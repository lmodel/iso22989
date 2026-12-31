# Change Log

## 2026-12-31

* **Corrected**: the adapt copy drops `aic_id` for LOKF's `id`, not `ai_rmf_id`; `.lokf/schema/iso22989.yaml`'s own notes and README.md both name `aic_id`.
* **Changed**: the mappings explanation names the nist-ai-100-1 mapping too; README.md's Mappings section now lists four targets, not three.
* **Changed**: the classes-and-enums count moved from CHANGELOG's Unreleased section to the released 0.1.0 section; the footnote now names that section.
* **Changed**: the knowledge sources map adds `examples`, the folder `datasets/example-data.md` already cites; the map had left it off its own list.
* **Changed**: the schedule now fires daily and picks the repository's own weekday, not a fixed Monday; the per-weekday cron lines and the day-matching step replaced the single Monday cron.
* **Changed**: the workflow now runs daily, not weekly; its cron moved from Mondays to every day.
* **Changed**: the build job now picks `ktl-website/` or `website/` by which one holds a `site.toml`, rather than always building `website/`.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The knowledge website workflow and the documentation site describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-07

* **Prose**: reworded 10 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Corrected**: The example data says life-cycle work ends on or after the day it begins, as `tests/test_data.py` checks, not strictly after.
* **Changed**: the neighbour copies number 35, since `tests/test_schema_rules.py` pins 13 more released schemas.
* **Changed**: a sub-role's role is now a schema rule, which `tests/test_data.py` holds to the role annotations.
* **Changed**: a mapping may name a neighbour's enum value, as the lmodel/nist-ai-100-1 mappings do.
* **Changed**: the overlap check now reads the bundle, NOTICE and the example data too.

## 2026-11-06

* **Changed**: `lokf.yaml` and `iso22989.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-05

* **Removal**: The overlay scaffold, with the scripts and the page it described.
* **Changed**: Scope says the OECD phases are read from the OECD's text.
* **Changed**: Regenerate and test drops the overlay step.
* **Changed**: Security policy follows the hardened watch.
* **Changed**: Check the wording against a copy of the standard adds the number check.
* **Changed**: The neighbours' adapt copies count 22.
* **Changed**: Security policy names the schema it covers.
* **Added**: Knowledge librarian (knowledge-librarian.yaml).
* **Added**: Knowledge registrar (knowledge-registrar.yaml).
* **Added**: Knowledge release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Build and test (main.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Documentation site.
* **Added**: Release.
* **Added**: Adapt copy.
* **Added**: The schema's adapt copy.
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: ISO/IEC 22989:2022.
* **Added**: The iso22989 LinkML schema.
* **Added**: The term and clause numbers.
* **Added**: ISO Open Data's records.
* **Added**: The overlay scaffold.
* **Added**: The generated artefacts.
* **Added**: The example data.
* **Added**: A bank as AI producer.
* **Added**: The neighbours' adapt copies.
* **Added**: Regenerate and test.
* **Added**: Move to another edition or amendment.
* **Added**: Check the wording against a copy of the standard.
* **Added**: AI covenant.
* **Added**: Security policy.
* **Added**: Licence and attribution.
* **Added**: Modelling choices.
* **Added**: Mappings and the SSSOM sets.
* **Added**: Scope.
* **Added**: Knowledge sources map.
* **Initialization**: Scaffolded the LOKF bundle for iso22989 with placeholder
  services. Real concepts to follow.
