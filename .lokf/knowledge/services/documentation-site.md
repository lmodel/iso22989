---
type: Service
id: https://w3id.org/lmodel/iso22989/knowledge/services/documentation-site
genre: reference
title: Documentation site
description: The knowledge website in `website/`, a Hugo site that the Knowledge website workflow publishes to GitHub Pages at `https://lmodel.github.io/iso22989`, built from the README, `docs/`, the schema's pages and the bundle. It replaces the mkdocs site.
resource: website
dependsOn:
  - https://w3id.org/lmodel/iso22989/knowledge/datasets/generated-artefacts
references:
  - https://w3id.org/lmodel/iso22989/knowledge/workflows/knowledge-website
sources:
  - id: website-readme.md
    resource: website/README.md
  - id: site.toml
    resource: website/site.toml
    title: the site's address, title and redirects
generated:
  by: process:ktl-librarian
  at: "2026-11-15T03:04:18Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-12-31T13:24:10Z"
---

# Documentation site

`website/` holds a Hugo site with a page per concept, a health page, a graph, the schema's pages and the docs.[^website-readme.md]

The `params.redirects` entries in `site.toml` keep the retired mkdocs site's addresses: each old element page redirects to its successor where it has one, and otherwise to the schema's index.[^site.toml]

[^website-readme.md]: website/README.md
[^site.toml]: website/site.toml, the site's address, title and redirects
