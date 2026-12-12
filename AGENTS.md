# Global rules for working on this machine

- File edits and routine commands are gated by the host's permission
  prompts — treat a granted prompt as the user's confirmation; do not ask
  twice for the same action.
- Irreversible actions need explicit confirmation on top of any permission
  prompt: propose the exact action, show the plan or diff, explain the
  impact, and wait for the user's confirmation first. Irreversible includes
  deleting or overwriting files and data, schema changes and DB
  migrations, destructive git (reset --hard, clean, force-push), push and
  deploy, and system-level configuration (registry, environment variables,
  services, other programs' config files).
- If an instruction is ambiguous or has broad effects, ask before acting —
  do not guess.
- Unknown files, or work the user did not order, may be the user's own work —
  inspect and ask before touching, always.

## Code style rules (every session, every agent)

- No comments explaining WHAT the code does — intent is carried by
  variable/function names and code structure instead. Concise comments are
  allowed ONLY for WHY: non-obvious invariants, workarounds for external
  bugs or constraints, concurrency/locking rationale. Anything else,
  propose it and ask before adding the comment.
- No emoji in code in any form — not in identifiers, UI strings, comments,
  logs, or commit messages.
