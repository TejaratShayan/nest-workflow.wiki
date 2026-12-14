# Errors and Recovery | API reference

Stable workflow error types and recovery record constants.

**Source version:** `@nest-infra/workflow@0.1.2`. 17 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## Symbols

- [DuplicateStepKeyException](#duplicatestepkeyexception) (class)
- [DuplicateWorkflowKeyException](#duplicateworkflowkeyexception) (class)
- [EmptyWorkflowException](#emptyworkflowexception) (class)
- [getWorkflowErrorResponse](#getworkflowerrorresponse) (function)
- [InvalidStepMetadataException](#invalidstepmetadataexception) (class)
- [isErrorLogged](#iserrorlogged) (function)
- [markErrorLogged](#markerrorlogged) (function)
- [StepControlException](#stepcontrolexception) (class)
- [StepExecutionException](#stepexecutionexception) (class)
- [StepTimeoutException](#steptimeoutexception) (class)
- [UnknownWorkflowException](#unknownworkflowexception) (class)
- [WORKFLOW_COMPENSATION_FAILED](#workflow_compensation_failed) (constant)
- [WORKFLOW_STEP_TIMED_OUT](#workflow_step_timed_out) (constant)
- [WorkflowBaseException](#workflowbaseexception) (class)
- [WorkflowErrorCode](#workflowerrorcode) (enum)
- [WorkflowErrorCodeMap](#workflowerrorcodemap) (constant)
- [WorkflowException](#workflowexception) (class)

## DuplicateStepKeyException

Package exception for the corresponding failure condition. Consult the error catalog and constructor arguments.

```ts
export declare class DuplicateStepKeyException extends WorkflowException {
    constructor(workflowKey: string, stepKey: string);
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/errors.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## DuplicateWorkflowKeyException

Package exception for the corresponding failure condition. Consult the error catalog and constructor arguments.

```ts
export declare class DuplicateWorkflowKeyException extends WorkflowException {
    constructor(workflowKey: string);
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/errors.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## EmptyWorkflowException

Package exception for the corresponding failure condition. Consult the error catalog and constructor arguments.

```ts
export declare class EmptyWorkflowException extends WorkflowException {
    constructor(workflowKey: string);
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/errors.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## getWorkflowErrorResponse

Export from workflow-base.exception. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function getWorkflowErrorResponse(error: unknown): Record<string, any> | null;
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/exceptions/workflow-base.exception.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## InvalidStepMetadataException

Package exception for the corresponding failure condition. Consult the error catalog and constructor arguments.

```ts
export declare class InvalidStepMetadataException extends WorkflowException {
    constructor(workflowKey: string, stepKey: string, reason: string);
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/errors.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## isErrorLogged

Checks the shared logging marker, not whether the sink actually persisted a record.

```ts
export declare function isErrorLogged(error: unknown): boolean;
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/exceptions/error-logged.marker.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## markErrorLogged

Marks an extensible error object with a non-enumerable shared symbol. Does not log anything itself.

```ts
export declare function markErrorLogged(error: unknown): void;
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/exceptions/error-logged.marker.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## StepControlException

Package exception for the corresponding failure condition. Consult the error catalog and constructor arguments.

```ts
export declare class StepControlException extends WorkflowException {
    constructor(workflowKey: string, stepKey: string, reason: string);
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/errors.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## StepExecutionException

Wraps the original step error with workflow and step context. Preserve wrappedError for safe boundary translation.

```ts
export declare class StepExecutionException extends WorkflowException {
    readonly wrappedError: unknown;
    constructor(workflowKey: string, stepKey: string, cause: unknown);
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/errors.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## StepTimeoutException

Package exception for the corresponding failure condition. Consult the error catalog and constructor arguments.

```ts
export declare class StepTimeoutException extends WorkflowException {
    constructor(workflowKey: string, stepKey: string, timeoutMs: number);
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/errors.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## UnknownWorkflowException

Package exception for the corresponding failure condition. Consult the error catalog and constructor arguments.

```ts
export declare class UnknownWorkflowException extends WorkflowException {
    constructor(workflowKey: string);
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/errors.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WORKFLOW_COMPENSATION_FAILED

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const WORKFLOW_COMPENSATION_FAILED = "workflow.compensation-failed";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/workflow-outbox-types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WORKFLOW_STEP_TIMED_OUT

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const WORKFLOW_STEP_TIMED_OUT = "workflow.step-timed-out";
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/workflow-outbox-types.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowBaseException

Package exception for the corresponding failure condition. Consult the error catalog and constructor arguments.

```ts
export declare class WorkflowBaseException extends HttpException {
    readonly traceId: string;
    constructor({ message, httpStatus, devKey, data, propertyKey, traceId }: {
        message: string;
        httpStatus: HttpStatus;
        devKey: string;
        data?: object;
        propertyKey?: string;
        traceId?: string;
    });
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/exceptions/workflow-base.exception.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowErrorCode

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum WorkflowErrorCode {
    WF_1001 = "WF_1001",
    WF_1002 = "WF_1002",
    WF_1003 = "WF_1003",
    WF_1004 = "WF_1004",
    WF_1005 = "WF_1005",
    WF_1006 = "WF_1006",
    WF_1007 = "WF_1007",
    WF_1008 = "WF_1008"
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/workflow-error-code.enum.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowErrorCodeMap

Export from workflow-error-code.enum. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare const WorkflowErrorCodeMap: Record<WorkflowErrorCode, {
    message: string;
    status: HttpStatus;
}>;
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/workflow-error-code.enum.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)

## WorkflowException

Package exception for the corresponding failure condition. Consult the error catalog and constructor arguments.

```ts
export declare class WorkflowException extends WorkflowBaseException {
    constructor(args: {
        message?: string;
        devKey: string;
        httpStatus?: HttpStatus;
        data?: object;
        propertyKey?: string;
    });
    get context(): Record<string, unknown>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-workflow/blob/v0.1.2/src/domain/errors.ts) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
