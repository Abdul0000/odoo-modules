# Anti-Patterns

Use this file for code reviews, rewrites, and audits.

## Backend

- Avoid `len(self.search(domain))` for counts; use `search_count(domain)`.
- Avoid record-by-record `write()` loops when one bulk `write()` is possible.
- Avoid raw SQL string interpolation; always pass parameters.
- Avoid `sudo()` as a substitute for missing ACLs or record rules.
- Avoid compute methods that issue queries inside a `for rec in self` loop when batch logic is possible.
- Avoid overriding `create`, `write`, or `unlink` without a clear reason and a `super()` call.

## Relational fields

- Avoid legacy x2many tuples in new or touched modern code; prefer `fields.Command`.
- Avoid assuming `employee.id == user.id`; map through `user_id`.

## XML / QWeb

- Avoid replacing whole views when XPath inheritance is enough.
- Avoid brittle XPath expressions anchored on translated text or unstable positions.
- Avoid introducing `attrs` back into modules already written with direct modifiers.
- Avoid `t-raw` unless the HTML safety model is explicit and already established by the host code.

## Frontend

- Avoid full file overrides when registry extension or `patch()` is enough.
- Avoid putting RPC shaping, access decisions, or business rules directly in Owl templates.
- Avoid inventing a new frontend folder layout when the host module already has one.

## Performance

- Avoid unindexed fields in heavy search domains on large tables.
- Avoid browsing very large recordsets and processing them in one shot when batching is safer.
- Avoid guessing at performance issues; inspect query count, domain shape, and indexes first.
