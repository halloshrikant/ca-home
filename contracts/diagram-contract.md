# Diagram contract

The canonical catalog is `ai-diagrams/catalog/diagrams.yaml`. Diagram source and sidecars live in `ai-diagrams`.

- Pattern IDs and diagram IDs are unique. A pattern may contain multiple views.
- An exact diagram ID selects one view. A unique design title/alias may also select one view.
- If a request identifies a pattern with multiple views but no view, ask which one. Do not return all views as a substitute.
- Resolve catalog entry -> source file -> adjacent README. Report missing paths rather than guessing.
- Read only the selected source and sidecar for one-view requests.
- Sidecars are the authority for one-line component explanations; unknown details remain unknown.
- Draw.io/Mermaid preview is an editor capability. Copilot selects and explains sources; VS Code extensions render them.
- A diagram is design intent, not implementation proof. Only the diagram owner may approve or alter source/status.
