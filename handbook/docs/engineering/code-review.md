# Code review

## Pull request size

Keep pull requests under **400 changed lines**. Larger changes should be split or need a short design note in the description.

## Approvals

Most repositories need **one approval**. The `payments` and `auth` services need **two approvals**, one of them from a code owner.

## Review speed

Reviewers should respond within **one business day**. If a PR waits longer, ping the `#code-review` channel in Cosmos.

## Comment conventions

- Prefix optional suggestions with `nit:` so the author knows they are not blocking.
- Use `blocking:` for anything that must change before merge.
- Approve with comments when only nits remain.
