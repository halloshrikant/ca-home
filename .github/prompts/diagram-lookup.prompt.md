# Diagram lookup prompt

Find and explain `<EXACT-DIAGRAM-ID-OR-UNIQUE-DESIGN-NAME>` in `ai-diagrams/catalog/diagrams.yaml`.

Select exactly one view. Pattern 5 and Pattern 6 have multiple diagrams; if only a pattern number is given, list the concise view names and ask the user to choose. Read only the selected diagram source and adjacent README. State pattern ID, diagram ID/title, status and source path. Explain the flow and components using sidecar text only. Do not invent details or list unrelated diagrams. Tell the user to open the `.drawio` or `.mmd` source in VS Code with a compatible preview extension.
