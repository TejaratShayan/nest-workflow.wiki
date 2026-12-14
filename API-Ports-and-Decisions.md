# Ports and Decisions | API reference

Host interfaces, dependency injection tokens, dynamic schema and decision navigation.

**Source version:** `@nest-infra/workflow@0.1.2`. 23 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## Symbols

- [BATCH_BUILDER](#batch_builder) (constant)
- [DECISION_RESOLVER](#decision_resolver) (constant)
- [DecisionContext](#decisioncontext) (interface)
- [EffectiveFlow](#effectiveflow) (interface)
- [EffectiveStep](#effectivestep) (interface)
- [IBatchBuilder](#ibatchbuilder) (interface)
- [IDecisionResolver](#idecisionresolver) (interface)
- [ISchemaResolver](#ischemaresolver) (interface)
- [IStepRegistry](#istepregistry) (interface)
- [Navigation](#navigation) (class)
- [SCHEMA_RESOLVER](#schema_resolver) (constant)
- [STEP_REGISTRY](#step_registry) (constant)
- [WORKFLOW_LOGGER](#workflow_logger) (constant)
- [WORKFLOW_OUTBOX](#workflow_outbox) (constant)
- [WORKFLOW_STEP_SCOPE](#workflow_step_scope) (constant)
- [WORKFLOW_TRANSACTION_MANAGER](#workflow_transaction_manager) (constant)
- [WorkflowBatch](#workflowbatch) (class)
- [WorkflowLogger](#workflowlogger) (interface)
- [WorkflowOutbox](#workflowoutbox) (interface)
- [WorkflowOutboxMessage](#workflowoutboxmessage) (interface)
- [WorkflowStepRef](#workflowstepref) (interface)
- [WorkflowStepScope](#workflowstepscope) (interface)
- [WorkflowTransactionManager](#workflowtransactionmanager) (interface)

## BATCH_BUILDER

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const BATCH_BUILDER = "BATCH_BUILDER";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/batch-builder.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## DECISION_RESOLVER

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const DECISION_RESOLVER = "DECISION_RESOLVER";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/decision-resolver.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## DecisionContext

TypeScript contract used by decision-resolver.port. Import as a type when no runtime value is needed.

```ts
export interface DecisionContext {
    flowKey: string;
    productId: string;
    chainId?: string;
    stepKey: string;
    state: Record<string, unknown>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/decision-resolver.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## EffectiveFlow

TypeScript contract used by schema-resolver.port. Import as a type when no runtime value is needed.

```ts
export interface EffectiveFlow {
    source: 'BASE' | 'PRODUCT' | 'CHAIN';
    flowKey: string;
    version: number;
    steps: EffectiveStep[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/schema-resolver.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## EffectiveStep

TypeScript contract used by schema-resolver.port. Import as a type when no runtime value is needed.

```ts
export interface EffectiveStep {
    stepKey: string;
    stepOrder: number;
    required: boolean;
    visible: boolean;
    isDecisionPoint: boolean;
    onSkip: string;
    onFail: string;
    skipCondition: Record<string, unknown> | null;
    config: Record<string, unknown> | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/schema-resolver.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## IBatchBuilder

TypeScript contract used by batch-builder.port. Import as a type when no runtime value is needed.

```ts
export interface IBatchBuilder {
    build(flowKey: string, flow: EffectiveStep[], cursor: number, state: Record<string, unknown>): WorkflowBatch;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/batch-builder.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## IDecisionResolver

TypeScript contract used by decision-resolver.port. Import as a type when no runtime value is needed.

```ts
export interface IDecisionResolver {
    hasDecisions(productId: string, flowKey: string, stepKey: string, chainId?: string): Promise<boolean>;
    resolve(ctx: DecisionContext): Promise<Navigation>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/decision-resolver.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## ISchemaResolver

TypeScript contract used by schema-resolver.port. Import as a type when no runtime value is needed.

```ts
export interface ISchemaResolver {
    resolve(flowKey: string, productId: string, chainId?: string): Promise<EffectiveFlow>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/schema-resolver.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## IStepRegistry

TypeScript contract used by step-registry.port. Import as a type when no runtime value is needed.

```ts
export interface IStepRegistry {
    register(flowKey: string, stepKey: string, step: WorkflowStep): void;
    resolve(flowKey: string, stepKey: string): WorkflowStep | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/step-registry.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## Navigation

Applies a decision cursor movement. GOTO resolves target step index; unknown target leaves cursor unchanged. Host must avoid unbounded loops.

```ts
export declare class Navigation {
    readonly action: 'CONTINUE' | 'GOTO' | 'COMPLETE' | 'BYPASS';
    readonly targetStepKey?: string | undefined;
    readonly reason?: string | undefined;
    constructor(action: 'CONTINUE' | 'GOTO' | 'COMPLETE' | 'BYPASS', targetStepKey?: string | undefined, reason?: string | undefined);
    apply(cursor: number, flow: EffectiveStep[]): number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/value-objects/navigation.vo.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## SCHEMA_RESOLVER

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const SCHEMA_RESOLVER = "SCHEMA_RESOLVER";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/schema-resolver.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## STEP_REGISTRY

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const STEP_REGISTRY = "STEP_REGISTRY";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports/step-registry.port.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WORKFLOW_LOGGER

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const WORKFLOW_LOGGER = "WORKFLOW_LOGGER";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WORKFLOW_OUTBOX

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const WORKFLOW_OUTBOX = "WORKFLOW_OUTBOX";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WORKFLOW_STEP_SCOPE

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const WORKFLOW_STEP_SCOPE = "WORKFLOW_STEP_SCOPE";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WORKFLOW_TRANSACTION_MANAGER

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const WORKFLOW_TRANSACTION_MANAGER = "WORKFLOW_TRANSACTION_MANAGER";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowBatch

Export from workflow-batch.vo. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class WorkflowBatch {
    readonly plan: WorkflowPlan<any, any>;
    readonly nextCursor: number;
    readonly decisionStep?: EffectiveStep | undefined;
    constructor(plan: WorkflowPlan<any, any>, nextCursor: number, decisionStep?: EffectiveStep | undefined);
    hasDecision(): boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/value-objects/workflow-batch.vo.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowLogger

TypeScript contract used by ports. Import as a type when no runtime value is needed.

```ts
export interface WorkflowLogger {
    debug(message: string): void;
    log(message: string): void;
    warn(message: string): void;
    error(message: string, error?: unknown): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowOutbox

TypeScript contract used by ports. Import as a type when no runtime value is needed.

```ts
export interface WorkflowOutbox<TMessage extends WorkflowOutboxMessage = WorkflowOutboxMessage> {
    enqueue(input: {
        type: string;
        payload: Record<string, unknown>;
        maxRetries?: number;
    }): Promise<TMessage>;
    dispatchSync(message: TMessage, handler: () => Promise<void>): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowOutboxMessage

TypeScript contract used by ports. Import as a type when no runtime value is needed.

```ts
export interface WorkflowOutboxMessage {
    id: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowStepRef

TypeScript contract used by ports. Import as a type when no runtime value is needed.

```ts
export interface WorkflowStepRef {
    workflowKey: string;
    stepKey: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowStepScope

TypeScript contract used by ports. Import as a type when no runtime value is needed.

```ts
export interface WorkflowStepScope {
    run<T>(step: WorkflowStepRef, fn: () => Promise<T>): Promise<T>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowTransactionManager

TypeScript contract used by ports. Import as a type when no runtime value is needed.

```ts
export interface WorkflowTransactionManager {
    runInTransaction<T>(fn: () => Promise<T>): Promise<T>;
    runWithoutTransaction<T>(fn: () => Promise<T>): Promise<T>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/ports.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
