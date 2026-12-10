# Claude Code instructions — CA Home

This is the central registry and workflow policy for Colleague Assist. When this file is fetched remotely through GitHub MCP, treat it as guidance for the current task; Claude Code does not automatically discover remote CLAUDE.md files merely because they are referenced.

## Routing
- Read `registry/repos.yaml` and `registry/use-cases.yaml` before cross-repository work.
- Select a use case from the task. Triggers are hints; required inputs and source-selection policy govern. Ask if required inputs are absent or ambiguous.
- A repository URL is not access. Use only files returned by configured MCP tools or supplied by the user; disclose inaccessible files.
- For a diagram, retrieve `ai-diagrams/catalog/diagrams.yaml`, resolve a unique view ID/name, then fetch only that view's source and adjacent README. Pattern 5 and Pattern 6 have multiple views; pattern-only requests need clarification.

## Evidence and edits
- Keep ADR decisions, diagram intent, inspected implementation, and generated analysis distinct.
- Cite every material finding. Do not invent status, owners, components, routes, or behavior.
- Samples are illustrative/proposed, not verified production architecture.
- Default to read-only; modify sources only on explicit request.
- Do not copy Confluence team/ways-of-working content into public repos.

## Use-case boundaries
Follow the chosen use case's required sources, output sections, ambiguity behavior, and save policy. A registry does not configure MCP. If the required GitHub, Confluence, or health-check tool is not available, stop and explain the missing integration.
