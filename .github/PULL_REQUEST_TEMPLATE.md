## What and why

<!-- What does this change, and why? Link the issue: "Fixes #123". -->

## How it was tested

<!-- Tests added or updated, manual checks, the Kafka setup you ran it against. -->

## Checklist

- [ ] `pnpm lint && pnpm typecheck && pnpm test && pnpm format:check` pass
- [ ] `pnpm check:boundaries` passes (only `packages/core` talks to Kafka)
- [ ] `pnpm docs:check` passes, if an API contract changed
- [ ] Docs in `docs/` updated, if behaviour or configuration changed
- [ ] `CHANGELOG.md` updated under "Unreleased", if users will notice the change
- [ ] No credentials, tokens or real cluster data in code, tests, fixtures or screenshots
