# Backend — domain playbook

Read before backend work: API design, database, auth, or production
readiness. Contract and failure paths are the feature, not extras.

## Contract first
- Contract before code. Every failure point is part of the feature:
  timeout, retry, idempotency, partial failure.

## API
- Plural-noun resources · one error shape `{error:{code,message,details}}`
  · pagination on every list · `/v1` from day one with multiple clients ·
  idempotency key on side-effecting POSTs (payment, order).

## Database
- Index WHERE/JOIN/ORDER columns, verified by a real plan.
- N+1 → eager load or batch.
- Shortest transactions, no external calls inside.
- Migrations in small separable steps, each with a rollback.
- Think hard before soft delete.

## Auth
- bcrypt/argon2 · never log passwords/tokens · httpOnly cookie beats
  localStorage · ownership check on every endpoint · rate-limit every
  public endpoint.

## Production
- Timeout every outbound call · retry idempotent-only with
  backoff+jitter+cap · request-id logs, no PII · health check + graceful
  shutdown · feature flag for risky changes.
- Never invent crypto or auth schemes.
