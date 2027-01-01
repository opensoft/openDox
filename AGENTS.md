Read AGENTS-shape.md first — the rules of this repository's shape.

This is the assembly root of **openDox** (`opendox`): the repository an
engineer clones. It holds `project.yaml`, the pins and the gate, and it mounts
the two legs.

| role | repository | path |
|---|---|---|
| assembly | `opensoft/openDox` | `.` |
| spec | `opensoft/openDox-spec` | `spec/` |
| code | `opensoft/openDox-code` | `code/` |

Everything below this line is openDox's own. The shape wrote the block above
once and does not pin this file, so how this project is built, tested, reviewed
and released belongs here and nothing upstream will overwrite it.

## Codex routing

For delegated work, use the [openDox role guide](.codex/README.md) and
the profiles in `.codex/agents/`. Assign one writer per feature worktree.
The lead verifies the diff and checks independently. Follow the task's
authorization and preserve unrelated changes.
