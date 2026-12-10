# Repository contract

`registry/repos.yaml` is the canonical index of repositories participating in this workspace.

- Repository IDs are unique, stable, lowercase kebab-case. URLs identify canonical sources.
- `owns` is authoritative ownership; `consumes` identifies inputs. A link does not imply local availability.
- `depends_on` is for workflow dependencies. `calls` is reserved for actual runtime interfaces.
- `contracts` and `specs` are paths relative to the owning repository.
- Add only verified repos; state what a repo owns and does not own.
- When ownership or a consumed artifact changes, update both registry records and affected contracts together.
