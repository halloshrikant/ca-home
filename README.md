# CA Home — architecture control plane

A reusable, documentation-only control plane for Colleague Assist (CA). It maps repositories, routes requests to use cases, and defines contracts. It does not own application code, diagram sources, ADR decisions, or Confluence team content.

## Start here

- `registry/repos.yaml` — repository purpose, type, tier, agent role, ownership, contracts, specifications, dependencies, and runtime calls.
- `registry/use-cases.yaml` — trigger examples, required inputs, source selection, and expected outputs.
- `contracts/` — cross-repository agreements.
- `ADR/` — ADR review instructions and authoring template; actual ADRs stay with their owners.
- `ai-diagrams/catalog/diagrams.yaml` — catalog in the sibling `ai-diagrams` repo.

## Local agent workspace

Clone `ca-home`, `ai-diagrams`, and `workspace-demo` into sibling folders and open `workspace-demo/colleague-assist.code-workspace`. A repository link is not workspace access. Install Mermaid and draw.io preview extensions in VS Code to render their source files.

## Source of truth

- Implementation repos: observed code behavior.
- `ai-diagrams`: architect-owned diagram source and catalog metadata; diagrams describe design intent, not proof of implementation.
- ADR owner: decision text and accepted rationale.
- Approved Confluence page: team structure. Do not copy it into these public repos.
- RepoSwarm output: generated analysis, not an approved design or decision.

Use the fixed YAML fields in `registry/` and the Markdown contracts/specs for prose. Add only verified sources; mark unknown details as unknown.
