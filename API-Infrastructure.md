# Infrastructure | API reference

Nest module, transaction manager, step registry, context, outbox and logging adapters.

**Source version:** `@nest-infra/workflow@0.1.2`. 12 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## Symbols

- [AlsWorkflowStepScope](#alsworkflowstepscope) (class)
- [currentWorkflowStep](#currentworkflowstep) (function)
- [NestWorkflowLogger](#nestworkflowlogger) (class)
- [OutboxWorkflowAdapter](#outboxworkflowadapter) (class)
- [PinnedPrismaClient](#pinnedprismaclient) (interface)
- [PinnedPrismaClientPool](#pinnedprismaclientpool) (interface)
- [PrismaWorkflowTransactionManager](#prismaworkflowtransactionmanager) (class)
- [StepRegistry](#stepregistry) (class)
- [TransactionClient](#transactionclient) (interface)
- [WorkflowModule](#workflowmodule) (class)
- [WorkflowModuleOptions](#workflowmoduleoptions) (interface)
- [WorkflowOutboxService](#workflowoutboxservice) (interface)

## AlsWorkflowStepScope

Runs a callback with workflow/step context using AsyncLocalStorage.

```ts
export declare class AlsWorkflowStepScope implements WorkflowStepScope {
    run<T>(step: WorkflowStepRef, fn: () => Promise<T>): Promise<T>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/workflow-step-context.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## currentWorkflowStep

Reads the current AsyncLocalStorage step reference, or undefined outside the scope.

```ts
export declare function currentWorkflowStep(): WorkflowStepRef | undefined;
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/workflow-step-context.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## NestWorkflowLogger

Export from nest-workflow-logger. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class NestWorkflowLogger implements WorkflowLogger {
    debug(message: string): void;
    log(message: string): void;
    warn(message: string): void;
    error(message: string, error?: unknown): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/nest-workflow-logger.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## OutboxWorkflowAdapter

Delegates record creation and synchronous dispatch to the host service. Does not provision a persistent worker.

```ts
export declare class OutboxWorkflowAdapter<TMessage extends WorkflowOutboxMessage> implements WorkflowOutbox<TMessage> {
    constructor(outbox: WorkflowOutboxService<TMessage>);
    enqueue(input: {
        type: string;
        payload: Record<string, unknown>;
        maxRetries?: number;
    }): Promise<TMessage>;
    dispatchSync(message: TMessage, handler: () => Promise<void>): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/outbox-workflow-adapter.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## PinnedPrismaClient

TypeScript contract used by prisma-workflow-transaction-manager. Import as a type when no runtime value is needed.

```ts
export interface PinnedPrismaClient<TClient extends TransactionClient> {
    client: TClient;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/prisma-workflow-transaction-manager.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## PinnedPrismaClientPool

Leases reusable one-connection clients. Bounded waiting and acquire timeout; concurrent client creation can exceed max in this version.

```ts
export interface PinnedPrismaClientPool<TClient extends TransactionClient, TLease extends PinnedPrismaClient<TClient> = PinnedPrismaClient<TClient>> {
    acquire(): Promise<TLease>;
    release(lease: TLease): void;
    discard(lease: TLease): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/prisma-workflow-transaction-manager.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## PrismaWorkflowTransactionManager

Leases a single-connection client, uses explicit BEGIN/COMMIT/ROLLBACK and transaction context. NoTransaction commits open work and releases the lease.

```ts
export declare class PrismaWorkflowTransactionManager<TClient extends TransactionClient, TLease extends PinnedPrismaClient<TClient> = PinnedPrismaClient<TClient>> implements WorkflowTransactionManager {
    constructor(pool: PinnedPrismaClientPool<TClient, TLease>, transactionContext: AsyncLocalStorage<TClient | undefined>);
    runInTransaction<T>(fn: () => Promise<T>): Promise<T>;
    runWithoutTransaction<T>(fn: () => Promise<T>): Promise<T>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/prisma-workflow-transaction-manager.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## StepRegistry

Stores registered workflow/step instances for dynamic resolution; host is responsible for registration lifecycle.

```ts
export declare class StepRegistry implements IStepRegistry {
    register(flowKey: string, stepKey: string, step: WorkflowStep): void;
    resolve(flowKey: string, stepKey: string): WorkflowStep | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/step-registry.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## TransactionClient

TypeScript contract used by prisma-workflow-transaction-manager. Import as a type when no runtime value is needed.

```ts
export interface TransactionClient {
    $executeRawUnsafe(statement: string): Promise<unknown>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/prisma-workflow-transaction-manager.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowModule

Global-by-default Nest dynamic module. Requires transaction and outbox providers; exports compiler, executor, step registry and step scope.

```ts
export declare class WorkflowModule {
    static register(options: WorkflowModuleOptions): DynamicModule;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/workflow.module.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowModuleOptions

Configuration contract for WorkflowModule. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface WorkflowModuleOptions {
    imports?: ModuleMetadata['imports'];
    providers: Provider[];
    global?: boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/workflow.module.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowOutboxService

TypeScript contract used by outbox-workflow-adapter. Import as a type when no runtime value is needed.

```ts
export interface WorkflowOutboxService<TMessage extends WorkflowOutboxMessage> {
    create(input: {
        type: string;
        payload: Record<string, unknown>;
        maxRetries?: number;
    }): Promise<TMessage>;
    flushSync(message: TMessage, handler: () => Promise<void>): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/infrastructure/outbox-workflow-adapter.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
