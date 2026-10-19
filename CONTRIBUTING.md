# Contributing to Kafka Nexus

Thanks for your interest. This guide applies to every repository in the
[kafkanexus](https://github.com/kafkanexus) organization; a repository's own `CONTRIBUTING.md` takes precedence.

## Before you start

- **Bugs:** open an issue with the bug report form first, unless the fix is a one-liner.
- **Features and larger changes:** open a feature request or a discussion before writing code, so we can agree on the
  approach. Pull requests for unagreed features may be closed.
- **Security problems:** never in a public issue or PR. Follow the [security policy](SECURITY.md).

## Development setup (kafka-nexus)

Requirements: Node 22 (see `.nvmrc`), pnpm 9 or later and Docker.

```bash
pnpm install
docker compose -f docker-compose.dev.yml up -d   # local Kafka on localhost:9092
pnpm dev                                          # daemon :4000, web UI :5173, extension watch
```

The full development guide is in [docs/development.md](https://github.com/kafkanexus/kafka-nexus/blob/main/docs/development.md).

## Making a change

1. Fork the repository and create a branch from `main` (`fix/…`, `feat/…`, `docs/…`).
2. Keep the change focused: one fix or feature per pull request.
3. Follow the dependency boundaries: only `packages/core` talks to Kafka; the web UI and the VS Code extension talk to
   the daemon. Validate external input with the Zod schemas in `packages/shared-dto`.
4. Add or update tests, and update `docs/` when behaviour or configuration changes.
5. Run the checks locally before pushing:

   ```bash
   pnpm lint && pnpm typecheck && pnpm test && pnpm format:check
   pnpm check:boundaries
   pnpm docs:check   # when you changed an API contract
   ```

   `make ci` runs the same steps as GitHub CI, including the Docker image and end-to-end tests.

6. Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org/) style, for example
   `fix(core): keep the consumer group when a tail reconnects`.
7. Open a pull request and fill in the template. Pull requests are squash-merged, so the PR title becomes the commit.

## Reviews

A maintainer reviews every pull request. Expect questions; they are about the code, not about you. If a PR has had no
response for a week, a polite ping is welcome.

## Code of conduct

Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).
