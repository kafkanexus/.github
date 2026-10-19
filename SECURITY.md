# Security policy

This is the default policy for every repository in the [kafkanexus](https://github.com/kafkanexus) organization. A
repository's own `SECURITY.md` takes precedence and may add scope notes.

## Reporting a vulnerability

Please **do not** open a public issue, discussion or pull request for a security problem.

Report it privately with GitHub's **Report a vulnerability** button on the affected repository's **Security** tab
(for Kafka Nexus: [report a vulnerability](https://github.com/kafkanexus/kafka-nexus/security/advisories/new)).

Include:

- the affected component (daemon, web UI, VS Code extension, REST API, Docker image or npm package) and version;
- what you found and its impact;
- steps or a proof of concept that reproduces it;
- whether the issue is already public anywhere.

Never include real cluster credentials, API tokens or production message data in a report.

## What to expect

| Step                   | Target                                     |
| ---------------------- | ------------------------------------------ |
| Acknowledgement        | within 3 working days                      |
| Initial assessment     | within 10 working days                     |
| Fix or mitigation plan | as soon as the issue is understood         |
| Advisory and credit    | published with the fix, unless you opt out |

We coordinate disclosure with you and ask that you give us a reasonable time to release a fix before going public.

## Supported versions

The latest released version receives security fixes. Older versions are not patched; upgrade to the latest release.
