# Copilot instructions — CA Home

Follow `AGENTS.md`; registries and contracts are the source of truth.

- Route requests using `registry/use-cases.yaml`; triggers are hints, not authorization or scope.
- Resolve repository ownership with `registry/repos.yaml`. Links do not grant file access.
- For diagrams, select by exact diagram ID or unique design title/alias. Pattern IDs can have multiple views: if the request says only “Pattern 6” or “Pattern 5,” ask which view instead of returning all.
- Read only the selected diagram and sidecar, plus the explicitly named ADR and implementation paths.
- Separate decisions, design intent, observed implementation, and generated analysis. Cite sources and disclose unavailable files.
- Do not invent facts or edit source ADR/diagrams unless explicitly asked. Never copy Confluence team data into this public repo.
