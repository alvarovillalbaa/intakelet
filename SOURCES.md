# Sources

The [original SDK brief and primary references](docs/references/sources.md) travel with the [package](package.json). The [onboarding note](docs/references/clous-onboarding-inspiration.md) identifies which ideas came from Clous. Follow the [document reader](docs/specs/document-extraction-v1.md), [public GitHub source](docs/specs/github-source-v2.md) and [durable host](docs/references/durable-sqlite.md) separately when checking a release.

## Onboarding sources at review time

The four files below match the Git blob IDs in the [14 November review](docs/references/clous-onboarding-inspiration.md). Use these links if a branch has moved. The Clous repositories require access.

- The [onboarding guide](https://github.com/clous-ai/cloush-frontend/blob/d0893f3cbb3c3f69e966e4cd721174873b9bbb5f/components/onboarding/README.md) and [wizard sequence](https://github.com/clous-ai/cloush-frontend/blob/d0893f3cbb3c3f69e966e4cd721174873b9bbb5f/components/onboarding/wizard/buildStepSequence.ts) describe the two setup flows.
- The [targeted guide](https://github.com/clous-ai/cloush-frontend/blob/d0893f3cbb3c3f69e966e4cd721174873b9bbb5f/components/onboarding/DynamicOnboardingGuide.tsx#L1-L65) covers only the lines the review inspected.
- The [organization command serializer](https://github.com/clous-ai/cloush-server/blob/07501301f753a8837393ef77c77f404f337cfd65/organizations/serializers/commands.py) records the server input boundary.

The file matches establish source identity. The review did not exercise a live Clous workflow.
