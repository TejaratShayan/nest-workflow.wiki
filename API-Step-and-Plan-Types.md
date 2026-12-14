# Step and Plan Types | API reference

Workflow definitions, metadata, retry/timeout, execution plans, conditions and transitions.

**Source version:** `@nest-infra/workflow@0.1.2`. 23 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## Symbols

- [ExecutionBoundary](#executionboundary) (enum)
- [ExecutionMode](#executionmode) (enum)
- [ExternalInTransactionWaiver](#externalintransactionwaiver) (interface)
- [flattenSteps](#flattensteps) (function)
- [FlowStepOverride](#flowstepoverride) (interface)
- [isWorkflowPlan](#isworkflowplan) (function)
- [ITransitionResolver](#itransitionresolver) (interface)
- [SkipCondition](#skipcondition) (interface)
- [StepCapability](#stepcapability) (enum)
- [StepControlAction](#stepcontrolaction) (enum)
- [StepResult](#stepresult) (enum)
- [StepRetryPolicy](#stepretrypolicy) (interface)
- [StepTimeoutPolicy](#steptimeoutpolicy) (interface)
- [TRANSITION_RESOLVER](#transition_resolver) (constant)
- [TransitionAction](#transitionaction) (enum)
- [TransitionContext](#transitioncontext) (interface)
- [TransitionResult](#transitionresult) (interface)
- [UNREVIEWED_EXTERNAL_IN_TRANSACTION](#unreviewed_external_in_transaction) (constant)
- [WorkflowDefinition](#workflowdefinition) (interface)
- [WorkflowPlan](#workflowplan) (interface)
- [WorkflowStep](#workflowstep) (interface)
- [WorkflowStepMetadata](#workflowstepmetadata) (interface)
- [WorkflowStepOrPlan](#workflowsteporplan) (type)

## ExecutionBoundary

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum ExecutionBoundary {
    Continue = "Continue",
    CommitBefore = "CommitBefore",
    NoTransaction = "NoTransaction"
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## ExecutionMode

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum ExecutionMode {
    Sync = "Sync",
    Async = "Async"
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## ExternalInTransactionWaiver

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface ExternalInTransactionWaiver {
    reason: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## flattenSteps

Export from types. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function flattenSteps<TRequest, TState>(items: ReadonlyArray<WorkflowStepOrPlan<TRequest, TState>>): WorkflowStep<string, TRequest, TState>[];
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## FlowStepOverride

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface FlowStepOverride {
    stepKey: string;
    stepOrder: number;
    required: boolean;
    skipCondition: SkipCondition | null;
    onSkip: StepControlAction;
    onFail: StepControlAction;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## isWorkflowPlan

Export from types. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function isWorkflowPlan<TRequest, TState>(item: WorkflowStepOrPlan<TRequest, TState>): item is WorkflowPlan<TRequest, TState>;
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## ITransitionResolver

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface ITransitionResolver {
    resolve(context: TransitionContext): Promise<TransitionResult>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## SkipCondition

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface SkipCondition {
    field: string;
    op: 'eq' | 'neq' | 'gt' | 'gte' | 'lt' | 'lte' | 'in' | 'nin';
    value: unknown;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## StepCapability

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum StepCapability {
    Validate = "Validate",
    Read = "Read",
    Write = "Write",
    External = "External"
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## StepControlAction

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum StepControlAction {
    Fail = "fail",
    Skip = "skip",
    Complete = "complete"
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## StepResult

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum StepResult {
    Ok = "ok",
    Skip = "skip",
    Complete = "complete"
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## StepRetryPolicy

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface StepRetryPolicy {
    maxAttempts: number;
    backoff?: 'fixed' | 'exponential';
    delayMs?: number;
    retryOn: (error: Error) => boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## StepTimeoutPolicy

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface StepTimeoutPolicy {
    ms: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## TRANSITION_RESOLVER

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const TRANSITION_RESOLVER = "TRANSITION_RESOLVER";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## TransitionAction

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum TransitionAction {
    CONTINUE = "CONTINUE",
    SKIP = "SKIP",
    GOTO = "GOTO",
    COMPLETE = "COMPLETE",
    MANUAL_REVIEW = "MANUAL_REVIEW",
    RETRY = "RETRY"
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## TransitionContext

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface TransitionContext {
    workflowKey: string;
    currentStepKey: string;
    stepOutput: unknown;
    workflowState: Record<string, unknown>;
    workflowInput: unknown;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## TransitionResult

Result contract returned by the corresponding operation.

```ts
export interface TransitionResult {
    action: TransitionAction;
    targetStepKey?: string;
    reason?: string;
    metadata?: Record<string, unknown>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## UNREVIEWED_EXTERNAL_IN_TRANSACTION

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const UNREVIEWED_EXTERNAL_IN_TRANSACTION: ExternalInTransactionWaiver;
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowDefinition

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface WorkflowDefinition<TRequest = unknown, TState = unknown> {
    readonly key: string;
    readonly steps: ReadonlyArray<WorkflowStep<string, TRequest, TState>>;
    createInitialState(): TState;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowPlan

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface WorkflowPlan<TRequest, TState> {
    readonly key: string;
    readonly steps: ReadonlyArray<WorkflowStepOrPlan<TRequest, TState>>;
    readonly createInitialState: () => TState;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowStep

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface WorkflowStep<TKey extends string = string, TRequest = unknown, TState = unknown> {
    readonly metadata: WorkflowStepMetadata<TKey>;
    execute(request: Readonly<TRequest>, state: TState): Promise<void>;
    compensate?(request: Readonly<TRequest>, state: TState): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowStepMetadata

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface WorkflowStepMetadata<TKey extends string = string> {
    key: TKey;
    name: string;
    version: number;
    description?: string;
    capability?: StepCapability;
    executionMode?: ExecutionMode;
    boundary?: ExecutionBoundary;
    retry?: StepRetryPolicy;
    timeout?: StepTimeoutPolicy;
    externalInTransaction?: ExternalInTransactionWaiver;
    tags?: string[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowStepOrPlan

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export type WorkflowStepOrPlan<TRequest, TState> = WorkflowStep<string, TRequest, TState> | WorkflowPlan<TRequest, TState>;
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
