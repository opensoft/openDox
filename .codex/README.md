# Codex roles for openDox

Start at the assembly root. Read `AGENTS.md` and `AGENTS-shape.md` before
working across the code and spec repositories. Use the task's existing scope,
owner and worktree. Run project builds and tests in `py-bench`.

## Choosing a role

| Role | Model | Effort | Assignment |
| --- | --- | --- | --- |
| `opendox-lead` | `gpt-6.2-astra` | max | Plan the work, assign files and verify the result. |
| `opendox-o` | `gpt-6.2-astra` | xhigh | Handle security, contracts, coupled changes and operational boundaries. |
| `opendox-s` | `gpt-6.2-sol` | high | Implement a bounded change with explicit files and checks. |
| `opendox-h` | `gpt-6-luna` | high | Follow a named pattern when all choices are specified. |
| `opendox-visual` | `gpt-6.1-terra` | high | Check visual behavior when the task calls for it. |

The project default is Astra at max effort. The default for delegated work is
Sol at high effort. Use the most specific role that covers the whole task.
Reserve `opendox-h` for tasks covered by a **Governed invariants** section in
the code repository. Otherwise use `opendox-s` or `opendox-o` according to risk.
Route security and contract work directly to `opendox-o`.

## Working together

- Keep one writer per feature worktree. Give each worker an explicit file
  scope and verification target. Preserve changes outside that assignment.
- Escalate an unsuccessful mechanical task to `opendox-s`, then to
  `opendox-o`. Return to planning if the higher tier cannot resolve it.
- Report unavailable models before changing the assignment. Distinguish
  requested settings from the model and effort the runtime confirms.
- The lead checks the final diff and test evidence independently. Delegation
  confers no permission to publish, merge, deploy or operate infrastructure.

The role files in `agents/` and the defaults in `config.toml` apply to
trusted project sessions. Existing sessions may retain their current settings.
Keep temporary task selectors, worktree paths and approvals with the task.
