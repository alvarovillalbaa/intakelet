# Five onboarding workflows

The [offline table](index.html) demonstrates review decisions on invented contacts. For actual files, start with the [playground](https://intakelet.vercel.app) or install the [SDK](../../README.md).

## 1. Review a customer CSV before migration

In the offline table, rows 1 and 4 identify the same person with different companies. Confirm the right company with the data owner. For this exercise keep Reed, exclude row 4, then exclude row 3 because its address is incomplete. **Inspect sources** shows that rows 2 and 5 still support one contact. In the [real SDK](../specs/sdk-v1.md), review mappings and explicit exclusions before `createPlan`.

## 2. Bring an implementation guide into a workspace

Create an example `guide.md` containing the phrase “source links”. In a new scratch directory with the SDK installed, inspect it and produce an import plan.

```sh
npx --no-install intakelet inspect --workspace demo --out draft.json guide.md
npx --no-install intakelet plan draft.json --out plan.json
```

Check the proposed knowledge chunks against the original text. After review, follow the [CLI example](../../README.md) to apply the plan to a new reference-host snapshot and search for the phrase. Verify that the result points to the right source.

## 3. Check what a public help center actually exposes

Use the playground's sample website first. Inspect the extracted quotations and coverage report together. For your own public HTTPS site, configure the [Node integration](../references/integration.md) and review any robots exclusions, inaccessible pages or partial coverage before accepting knowledge. Keep authenticated content outside this workflow.

## 4. Separate readable documents from attachments

Use the [document decoder](../references/document-extraction.md) with a staged, synthetic PDF and a plain-text control. Compare extraction status, source location and version. If a PDF has no text layer, keep its incomplete status visible. An attachment receipt establishes byte preservation only. Local image OCR needs separately configured language data.

## 5. Resume a paginated migration

In the [SQLite host guide](../references/durable-sqlite.md), follow the reviewed page through output rows, acknowledgement and checkpoint. If a client loses its response, check the exact workspace, batch and revision before continuing. Keep earlier acknowledged pages intact. For a [GitHub Issues V2 source](../specs/github-source-v2.md), use a fresh reviewed connection and retain the opaque continuation. A completed scan cannot establish that missing rows were deleted.
