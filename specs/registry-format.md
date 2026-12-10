# Registry format specification — version 1

`registry/repos.yaml` and `registry/use-cases.yaml` use YAML 1.2, two-space indentation, unique IDs, and no long prose in records.

Repository required fields: `id`, `name`, `url`, `purpose`, `type`, `tier`, `agent`, `owns`, `consumes`, `triggers`, `contracts`, `specs`, `depends_on`, `calls`.
- `type`: `control-plane | architecture-source | application | data | workspace | external-source | tool`.
- `tier`: `core | supporting | optional` (workflow importance, not production criticality).
- `calls`: runtime API/service interfaces only; `[]` for docs-only repos.

Use-case required fields: `id`, `name`, `triggers`, `required_inputs`, `sources`, `selection`, `output_sections`, `save`.
Triggers route likely intent; explicit inputs and selection rules control scope.
