---
type: Explanation
id: https://w3id.org/lmodel/iso22989/knowledge/explanations/mappings
genre: explanation
title: Mappings and the SSSOM sets
description: "Where the schema crosses to other vocabularies: inline mappings to released gist, nist-ai-100-1, SPDX and UCO classes, each tested. The nine SSSOM sets are gone, since a matching tool wrote them and most targets no longer exist."
references:
  - https://w3id.org/lmodel/iso22989/knowledge/datasets/neighbour-copies
sources:
  - id: readme.md
    resource: README.md
    title: Mappings
  - id: test_schema_rules.py
    resource: tests/test_schema_rules.py
generated:
  by: process:ktl-librarian
  at: "2026-12-31T13:24:10Z"
status: draft
---

# Mappings and the SSSOM sets

The README lists each mapping, and the schema is the only place they are maintained.[^readme.md] `tests/test_schema_rules.py` checks that each names a class or an enum value of a released copy.[^test_schema_rules.py]

The SSSOM sets were removed, since a matching tool wrote them, no source confirmed their rows, and most named terms that no longer exist.[^readme.md]

[^readme.md]: README.md, Mappings
[^test_schema_rules.py]: tests/test_schema_rules.py
