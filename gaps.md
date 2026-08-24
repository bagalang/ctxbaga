# ctxbaga — gaps

## C1 — no cancel tree

`ctx_cancel` only flips this handle. Children are value copies; canceling
a parent does not auto-cancel descendants (Go's `WithCancel` tree is M2).

## C2 — no select integration

`ctx_done` is polled; no channel closed on cancel (needs CSP + language).

## C3 — `ctx_remaining_ms` ignored cancel

**Symptom.** After `ctx_cancel`, remaining still showed time until the
deadline, so a wait loop could sleep on a dead context.

**Workaround.** Canceled → `0`. No deadline → `-1`. Past deadline → `0`.

**Verdict.** Closed 2026-08-24.
