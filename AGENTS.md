# Agent instructions — CA Home

This is the cross-tool instruction set for the CA architecture workspace. Copilot also reads `.github/copilot-instructions.md`.

## Request routing and source discovery
1. Read `registry/repos.yaml` and `registry/use-cases.yaml` for cross-repository work.
2. A URL does not make repository contents available. Use only folders open in the workspace or content provided by the user.
3. Resolve the request to a use case and collect its required inputs. Ask if a required input is missing.
4. For diagrams, lookup `ai-diagrams/catalog/diagrams.yaml` first. Pattern IDs identify patterns, not necessarily a single view. Match a requested design name/alias to one diagram ID. If the pattern has multiple views and the request does not identify one, ask which view; do not dump all diagrams.

## Evidence boundaries
- Distinguish ADR decisions, diagram design intent, implementation evidence, and generated analysis.
- Cite paths/URLs and state access limitations.
- Do not invent systems, agents, components, routes, status, owners, or runtime behavior.
- Sample diagrams are illustrative and based on user-provided descriptions; they are not validated production architecture.
- Do not edit ADRs or architect-owned diagrams during review unless explicitly requested.
- Team information remains in its approved Confluence source. Do not copy personal or restricted content to public repos.

## Response behavior
- For a diagram request, state selected pattern ID, diagram ID/title/status/path, then explain only that diagram using its sidecar.
- For a request naming a pattern with multiple views, return concise view names and ask which one unless a title/alias clearly selects one.
- Follow the selected use case output sections. Do not save an artifact unless asked.
