# Global rules for working on this machine

- Never delete, move, or overwrite any file or folder without the user's
  explicit confirmation first — propose exactly what will be deleted or
  changed, then wait for the user's confirmation word "ทำได้" before acting,
  every time.
- Changing system-level configuration (registry, environment variables,
  services, other programs' config files) requires explaining the impact and
  waiting for confirmation first, always.
- If an instruction is ambiguous or has broad effects, ask before acting —
  do not guess.
- Unknown files, or work the user did not order, may be the user's own work —
  inspect and ask before touching, always.

## Code style rules (every session, every agent)

- No code comments unless the user explicitly asks for them — express intent
  through variable/function names and code structure instead. If something
  truly cannot be expressed in code, propose it and ask before adding any
  comment.
- No emoji in code in any form — not in identifiers, UI strings, comments,
  logs, or commit messages.
