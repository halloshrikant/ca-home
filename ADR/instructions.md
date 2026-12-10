# ADR review instructions

## Required inputs
ADR path/URL, one diagram ID or unique design name, review question, and implementation repos/paths if implementation alignment is in scope.

## Workflow
1. Read the `adr-design-review` use case and evidence contract.
2. Resolve the requested design view in `ai-diagrams/catalog/diagrams.yaml`.
3. Pattern 6 and Pattern 5 each have multiple views. If a request gives only the pattern number, ask which view. A unique design name (for example `steering agent design`) is sufficient.
4. Read only the selected diagram source and adjacent README, named ADR, and explicitly scoped implementation sources.
5. State selected IDs/title/status/path and inaccessible sources.
6. Report supported alignment, conflicts/gaps, assumptions, open questions, recommendation, and limitations; cite sources.
7. Do not edit ADRs or diagrams or save a review unless asked.

## Example request
> Review ADR `<path>` against the `steering agent design` view in Pattern 6 for `<question>`. Read only that catalog entry, its diagram and adjacent README, and these implementation paths: `<paths or none>`. Ask if it is not unique. Cite evidence and do not edit sources.
