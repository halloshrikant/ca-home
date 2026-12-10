# CA Home — architecture control plane

A documentation-only registry and workflow guide for Colleague Assist.

- `CLAUDE.md`: Claude Code guidance for this repository and its cross-repository workflows. The local workspace entry point instructs Claude to fetch this file through GitHub MCP when needed.
- `registry/repos.yaml`: repository identity, purpose, type, tier, ownership, contracts/specs, and dependencies.
- `registry/use-cases.yaml`: triggers, required inputs, source selection, ambiguity rules, outputs, and save policy.
- `contracts/`: cross-repository agreements and evidence rules.
- `ADR/`: review instructions and authoring template; actual ADR decisions remain with their owners.

The README and registry are pointers/metadata, not source content. See [`workspace-demo`](https://github.com/halloshrikant/workspace-demo) for the one-repository user setup. Remote instructions are applied only when the agent fetches and reads them; links do not automatically chain or grant access.
