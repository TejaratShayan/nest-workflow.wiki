# Workflow implementation scenarios and acceptance tests

## Scenario A: pure read-only flow

Use the executable greeting example in the [read-only guide](Guide-Complete-read-only-example). Configure a transaction port whose runWithoutTransaction invokes the callback and whose runInTransaction throws, and an outbox that rejects all operations. Mark read/validate steps NoTransaction. This prevents accidental writes from using a fake transaction adapter.

Register once on module init, compile to validate the definition, and execute with new input. Assert two executions do not share state. The compiler cache should reuse a plan for the same key; do not mutate step objects.

## Scenario B: transactional create with a repository

Use [the integrated document application](https://github.com/TejaratShayan/nest-workflow/blob/main/docs/integration.md) as the full wiring reference. The repository obtains db from shared transactionContext, falling back to the main client outside a transaction. The workflow's validate and persist steps use Continue. Perform a real integration test against a disposable PostgreSQL schema.

Add a final step that deliberately throws *after* the insert, inside the same transaction group. Verify the inserted row does not exist after the request fails. Verify the leased connection can be used by a subsequent request. NoTransaction would break this atomicity, so the compiler rejects a Write step with that boundary.

## Scenario C: compensation after a commit boundary

Construct three steps: persist reservation (Write + Continue), call a read-only remote metadata provider (External + NoTransaction), then save result (Write + Continue). Give the reservation step an idempotent compensation that cancels only its own reservation. If the third step fails, the first is already committed and must be compensated explicitly. It is not enough to assert that the third step rolled back.

Test both successful compensation and compensation failure. Confirm recovery records are observable through the actual outbox port; introduce a sink failure and verify the original business exception remains observable. Never blindly compensate an operation that might have completed externally without a confirmed outcome.

## Scenario D: retries with explicit transient classification

```ts
import { StepCapability, ExecutionBoundary } from '@nest-infra/workflow';
const readPolicy = {
  key: 'metadata.read',
  name: 'Read metadata',
  version: 1,
  capability: StepCapability.External,
  boundary: ExecutionBoundary.NoTransaction,
  retry: {
    maxAttempts: 3,
    backoff: 'exponential' as const,
    delayMs: 100,
    retryOn: (error: Error) => error.name === 'TransientReadError',
  },
};
```

This is metadata, not a complete step. The actual HTTP client should enforce its own deadline. Simulate two transient failures and a third success; verify exactly three calls. Simulate a permanent refusal and verify one call. Verify the operation is safe to repeat and no partially mutated state leaks across attempts.

## Scenario E: dynamic overrides

```ts
import { FlowStepOverride, StepControlAction } from '@nest-infra/workflow';
const overrides: FlowStepOverride[] = [{
  stepKey: 'optional-enrichment',
  stepOrder: 20,
  required: false,
  skipCondition: { field: 'input.includeMetadata', op: 'eq', value: false },
  onSkip: StepControlAction.Skip,
  onFail: StepControlAction.Skip,
}];
```

Validate the effective order and ensure required checks cannot be skipped or reordered around authorization. Unmentioned steps run after explicitly ordered overrides, so include all necessary preceding steps or avoid overriding order. Test true/false condition, missing property, optional failure, and Complete separately. Do not use a partial override as proof of a safe execution order.

## Scenario F: recorded external call

Set External + NoTransaction + ExecutionMode.Sync only after binding a real OutboxWorkflowAdapter. Its host service must create a durable message and dispatch the supplied handler synchronously. Inspect persisted type/payload and outcome, test a duplicate operation and ensure the handler is idempotent. Verify failed dispatch and restart recovery using host infrastructure. The package does not provide a background consumer for generic workflow step keys.

## Verification matrix

| Check | Expected |
|---|---|
| Duplicate registration | WF_1002. |
| Duplicate leaf key in flattened plan | WF_1003 on compile. |
| Empty plan | WF_1004. |
| External with no boundary/waiver | WF_1008. |
| Write with NoTransaction | WF_1008. |
| Retry without predicate | WF_1008. |
| Timeout on Write/External | WF_1008. |
| Async step | WF_1008. |
| Unknown plan | WF_1001. |
| Ordinary step error | WF_1005 with wrappedError; host maps safely. |
| Nested NoTransaction | Connection released across remote call; prior commit is explicit. |
| Rollback | Failed group changes absent in real database. |
| Compensation | Prior successful committed steps handled in reverse order. |
| Concurrency | No state or connection sharing between unrelated executions. |
| Dynamic decision | No unbounded loop; configuration is authorized. |

Unit tests alone cannot prove host database/outbox correctness. Run the package's existing [consumer smoke example](https://github.com/TejaratShayan/nest-workflow/blob/main/examples/consumer-smoke.cjs) for an executable no-database baseline, then test the real infrastructure.

[Home](Home) · [API index](API-Index)
