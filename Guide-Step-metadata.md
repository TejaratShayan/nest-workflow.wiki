# Step metadata

| Field | Meaning |
|---|---|
| key, name, version | Required stable step identity, label and version. |
| description, tags | Optional descriptive metadata. |
| capability | Validate, Read, Write, External. |
| executionMode | Sync is supported. Async is reserved and rejected by the compiler in this release. |
| boundary | Continue, CommitBefore, NoTransaction. |
| retry | maxAttempts, optional fixed/exponential backoff and delayMs, required retryOn predicate. |
| timeout | ms; allowed only on steps that are not Write or External. |
| externalInTransaction | Explicit justification for an external call that deliberately holds a DB transaction. |

The default path is transactional; for pure read/validation workflows set NoTransaction explicitly if no transaction adapter is available. Do not copy the exported legacy unreviewed waiver into new steps.

### Transactions, external calls and compensation

- Continue: keep work in the current transaction group.
- CommitBefore: commit prior work, then start a new transaction group.
- NoTransaction: commit open work, release the pinned connection, execute without a database transaction, then start a fresh group when needed. This applies to nested workflows too.
- The executor compensates already committed successful steps in reverse order when a later group fails; rolled-back steps do not need normal DB compensation. Compensation is application code, not automatic rollback of an external API. Failed compensation is logged and recovery recording is best effort; inspect and reconcile incomplete operations.
- External steps should use NoTransaction unless a documented, reviewed waiver is justified. Never keep a database transaction open across a slow network call.
- A workflow timeout is not a cancellation guarantee. The compiler rejects timeout metadata on Write and External steps, and rejects Write + NoTransaction. For external calls use a real deadline/AbortSignal in the HTTP client, not workflow timeout metadata. Make writes/external effects idempotent.
- Retry only errors explicitly classified as transient, and only when replay is safe. Never retry arbitrary validation/financial/business refusals.

```ts
// Metadata fragment for an idempotent external read.
const metadata = {
  key: 'fetch-metadata',
  name: 'Fetch metadata',
  version: 1,
  capability: StepCapability.External,
  boundary: ExecutionBoundary.NoTransaction,
  retry: {
    maxAttempts: 2,
    backoff: 'fixed' as const,
    delayMs: 200,
    retryOn: (error: Error) => error.name === 'TransientReadError',
  },
};
```

---
[Home](https://github.com/TejaratShayan/nest-workflow/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
