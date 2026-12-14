# Compiler and Executor | API reference

Workflow registration, compilation, execution and use-case abstractions.

**Source version:** `@nest-infra/workflow@0.1.2`. 4 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## Symbols

- [AbstractUseCase](#abstractusecase) (class)
- [AbstractWorkflowResolver](#abstractworkflowresolver) (class)
- [WorkflowCompiler](#workflowcompiler) (class)
- [WorkflowExecutor](#workflowexecutor) (class)

## AbstractUseCase

Typed abstract execute(input) contract only; the application implements execution and result mapping.

```ts
export declare abstract class AbstractUseCase<TInput, TResult> {
    abstract execute(input: TInput): TResult | Promise<TResult>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/application/abstract.usecase.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## AbstractWorkflowResolver

Runs dynamic batches using host schema, batch and decision resolvers. The host owns decision data and termination guarantees.

```ts
export declare abstract class AbstractWorkflowResolver<TInput, TState> {
    protected readonly schemaResolver: ISchemaResolver;
    protected readonly batchBuilder: IBatchBuilder;
    protected readonly decisionResolver: IDecisionResolver;
    protected readonly engine: WorkflowExecutor;
    abstract readonly flowKey: string;
    constructor(schemaResolver: ISchemaResolver, batchBuilder: IBatchBuilder, decisionResolver: IDecisionResolver, engine: WorkflowExecutor);
    resolve(payload: TInput, productId: string, chainId?: string): Promise<TState>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/application/abstract-workflow-resolver.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowCompiler

Registers definitions, validates step metadata, flattens nested plans for duplicate checks, and caches compiled immutable plan shells. Compile rejects empty or unknown plans.

```ts
export declare class WorkflowCompiler {
    register<TRequest, TState>(definition: WorkflowDefinition<TRequest, TState>): void;
    compile<TRequest, TState>(key: string): WorkflowPlan<TRequest, TState>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/application/workflow-compiler.service.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowExecutor

Creates state per execution, applies overrides, splits into transaction groups, executes steps with policies and compensates committed work on failure. No durable state store.

```ts
export declare class WorkflowExecutor {
    constructor(transactionManager: WorkflowTransactionManager, outbox: WorkflowOutbox, logger: WorkflowLogger, stepScope?: WorkflowStepScope);
    execute<TRequest, TState>(plan: WorkflowPlan<TRequest, TState>, input: TRequest, overrides?: FlowStepOverride[]): Promise<TState>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/application/workflow-executor.service.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
