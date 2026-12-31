---
type: Service
id: https://w3id.org/lmodel/iso22989/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge librarian (knowledge-librarian.yaml)
description: The sidecar's scheduled agent run that keeps the bundle in step with the repository and opens a pull request for a person to review. It is inert until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.
resource: .github/workflows/knowledge-librarian.yaml
references:
  - https://w3id.org/lmodel/iso22989/knowledge/playbooks/knowledge-sources
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment
generated:
  by: process:ktl-librarian
  at: "2026-12-31T13:24:10Z"
status: draft
---

# Knowledge librarian (knowledge-librarian.yaml)

The workflow's schedule fires every day, and a run goes ahead on one weekday of this repository's own: `KNOWLEDGE_LIBRARIAN_DAY` when it is set, else the one the repository's numeric ID picks. It also runs by hand. It never pushes to the default branch and never merges. It stays inert until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.[^knowledge-librarian.yaml]

Its `refresh` job runs the agent with a read-only token and no git credentials, and only its `publish` job, which runs no agent code, can push a branch and open the pull request.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment
