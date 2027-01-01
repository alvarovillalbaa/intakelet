# Contributing to Intakelet

Read [AGENTS.md](AGENTS.md), the [SDK contract](docs/specs/sdk-v1.md) and the [integration guide](docs/references/integration.md). Choose the owning surface before proposing an API change. Review the matching [migration](docs/references/migration-integration.md), [document](docs/references/document-extraction.md) or [onboarding](docs/references/onboarding-components.md) contracts.

- Use small, invented inputs. Include the proposed mapping, explicit exclusions, source locations and expected result. Keep invalid rows, partial extraction and unconfirmed writes visible.
- Keep host authority separate from client payloads. Preserve atomic revisions, idempotent retries, exact receipts and the application's responsibility for authentication. Render imported data as text.
- For documentation changes, check links and run `git diff --check`. For implementation work, propose the smallest new authored case in the appropriate unit, integration, end-to-end or adversarial test area. Apply the storage, network and execution boundaries in AGENTS.md. Keep closed release archives, prior failures and proof records intact.
- In the pull request, identify the affected SDK version and whether your evidence covers source behavior, an installed package or a real integration. State which checks ran and which remain open.

Never include provider tokens, customer files or local databases. Contributions follow the existing [MIT license](LICENSE).
