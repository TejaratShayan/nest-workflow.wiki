# Workflow architecture and execution internals

## 1. Responsibility boundaries

The compiler and executor are in-process services, not a persistent orchestrator, BPMN interpreter or distributed job scheduler. Business steps and all durable infrastructure live in the consumer.

```mermaid
flowchart TD
  A[Use case] --> B[Compiler: register and compile]
  B --> C[Immutable plan shell]
  C --> D[Executor: initial state]
  D --> E[Flatten steps and apply overrides]
  E --> F[Split execution groups]
  F --> G[Transaction adapter]
  F --> H[No transaction adapter]
  G --> I[Step scope and policies]
  H --> I
  I --> J{Failure or control action?}
  J -->|Continue| F
  J -->|Completed| K[State]
  J -->|Failure| L[Reverse compensation]
  L --> M[Wrapped exception]
```

WorkflowModule registers ordinary Nest providers. Default logger is NestWorkflowLogger; default step scope uses AsyncLocalStorage. Bind WORKFLOW_TRANSACTION_MANAGER and WORKFLOW_OUTBOX even if outbox is forbidden. Compile and executor are shared application providers; log search in Logger has its own separate instance.

## 2. Definition, plan and registration

A definition supplies key, ordered steps and createInitialState. A step implements execute(request, state) and may implement compensate(request, state). Nested WorkflowPlan values can appear among steps and flattenSteps yields the ordered leaf steps. Use a new state object per execution. Input is read-only at type level, not deeply frozen.

Registration rejects duplicate workflow keys and validates step metadata before storing definitions. Compilation rejects unknown workflows, empty flattened plans and duplicate leaf step keys. A compiled plan caches a frozen outer object and frozen steps array; underlying step objects and metadata are not recursively frozen. Do not mutate them after registration.

| Metadata | Registration rule |
|---|---|
| capability External | NoTransaction required unless externalInTransaction.reason is nonempty. |
| capability Write | Cannot use NoTransaction. |
| retry | retryOn function required; maxAttempts must be integer >=1. |
| timeout | ms must be positive; forbidden on Write or External. |
| executionMode Async | Rejected. |
| executionMode Sync | Normal synchronous execution; explicitly Sync + External opts into recorded external execution. |

Compiler checks are guardrails based on declared metadata, not runtime proof that a step never performs writes. Be honest about capability.

## 3. State, group boundaries and connection affinity

By default ordinary steps execute in a transaction group. Continue keeps the current group, CommitBefore ends the preceding group and starts a new one, NoTransaction is isolated from transaction groups. The transaction adapter is responsible for making the boundaries real.

Example:

| Order | Step | Boundary | Effect |
|---|---|---|---|
| 1 | Validate | Continue | First transaction group. |
| 2 | Persist draft | Continue | Same group. |
| 3 | Read remote metadata | NoTransaction | Commit group 1, release the pinned client, perform remote read. |
| 4 | Persist result | Continue | New transaction group. |
| 5 | Verify invariant | Continue | Same group; failure rolls back this group. |

With the Prisma adapter, outer and nested scopes use an explicit connection-affine transaction. A normal multi-connection pool cannot safely run separate BEGIN, write and COMMIT statements. Use a pinned client backed by one connection and the same transactionContext in repositories. NoTransaction commits what is open, including a transaction inherited from an outer workflow. It is not a savepoint. Never promise atomicity across that boundary.

A failure after prior commits can trigger compensation of successful steps in already committed groups, in reverse order. A failure in a group rolls back that group; no normal compensation is needed for DB writes rolled back by that group. External effects not covered by rollback require application-owned compensation/idempotency. Validate behavior under nesting and failures, not just single-level happy paths.

## 4. Retry and timeout

Retry is per step, not a replay of the entire workflow. maxAttempts includes the first call. Fixed backoff uses delayMs; exponential uses delayMs * 2^(attempt-1) after a failed attempt. Missing delay defaults to zero. retryOn receives an Error (non-Error throws are converted for the predicate). Do not use retryOn=()=>true for business writes.

A retry can run against the same mutable state and transaction; if a failed attempt has changed state or invalidated the transaction, replay is not automatically safe. Prefer retryable reads and explicit idempotency/recovery. The executor does not restore arbitrary mutated state.

A timeout uses a race to stop waiting, not cancellation. The compiler prohibits timeouts on declared Write and External steps. For external calls use a real client deadline and propagate cancellation. A timed-out step can continue running; avoid state mutation after timeout.

## 5. Recorded external operations and recovery

Explicit StepCapability.External + ExecutionMode.Sync opts into recording through the outbox port. The executor enqueues a message of the step key containing input/state and runs the handler through dispatchSync; retry policy still applies. Omitting executionMode on an External step does not opt into this record. Do not persist secrets or unbounded state in that payload. Host storage and dispatch must support the intended consistency, retry and idempotency contracts.

The engine can record workflow.compensation-failed and workflow.step-timed-out. These are recovery records, not automatically routed events. Payload contains workflowKey, stepKey and error or timeoutMs. Recording is best effort; a storage failure cannot replace the original failure. A failed compensation is logged and processing of other compensations can continue. Implement operational reconciliation.

Async execution mode exists as an enum but registration rejects it. A durable worker, background queue, scheduling, persisted state and resume behavior must be implemented in the host if required.

## 6. Overrides and decision navigation

Overrides are sorted by stepOrder, then unmentioned steps follow original order. Unknown step keys are ignored with logging. Validate uniqueness and permitted ordering in the host; duplicate overrides can duplicate a step in the effective order. Do not accept arbitrary override data from unauthenticated callers.

SkipCondition supports eq/neq (strict equality), numeric gt/gte/lt/lte, in/nin membership. Field lookup accepts input.x or state.x; without explicit prefix, input is tried first and then state. Unknown paths can evaluate to undefined. Validate field names and values at the configuration boundary.

StepControlAction Fail propagates failure; Skip continues; Complete stops the flow early. An optional required=false failure can skip according to executor control policy. Complete is an intentional early result, not a rollback. A skipped step may leave partial in-memory state if it already mutated state. Do not make security validation optional.

AbstractWorkflowResolver resolves an effective flow by host identifiers, marks decision points, builds batches and executes each plan. IDecisionResolver supplies Navigation. GOTO resolves target index; unknown target leaves cursor unchanged, COMPLETE ends the flow. CONTINUE/BYPASS do not independently define new application persistence. Host must ensure progress and termination; no general cycle detector or durable resume is supplied.

## 7. Error catalog

| devKey | Meaning | HTTP status in package map |
|---|---|---|
| WF_1001 | Unknown workflow | 404 |
| WF_1002 | Duplicate workflow key | 500 |
| WF_1003 | Duplicate step key | 500 |
| WF_1004 | Empty workflow | 500 |
| WF_1005 | Step execution failure | 500 |
| WF_1006 | Step timeout | 500 |
| WF_1007 | Step control failure | 400 |
| WF_1008 | Invalid step metadata | 500 |

StepExecutionException retains wrappedError and context. Translate safe application errors at the HTTP/GraphQL boundary. The package's WorkflowBaseException is not the Exception package's class. Share the log marker for duplicate-stack suppression; the default workflow logger can log error messages/stacks, so keep secrets out of exceptions.

## 8. Adapter design checklist

- Transaction port must implement the exact grouping and nesting semantics.
- Repositories must share the same transaction-context instance; never cache the selected client globally.
- Outbox implementation owns durable storage, handler behavior, recovery and idempotency.
- Step registry and compiler registration are host initialization work; use stable keys and versions.
- Step scope exposes workflowKey and stepKey for history metadata.
- Avoid writes without proper capability, retrying non-idempotent operations, and dynamic decisions that can loop.

[API index](API-Index) · [Infrastructure contracts](API-Infrastructure) · [Implementation scenarios](Implementation-Scenarios)
