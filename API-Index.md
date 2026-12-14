# Public API index

Every name exported by `@nest-infra/workflow@0.1.2` is listed here. This includes runtime values, type-only contracts and compatibility aliases. Not every exported helper is intended as the recommended entry point. Use the implementation guides first.

**79 public names** · [Source at v0.1.2](https://github.com/TejaratShayan/nest-workflow/tree/v0.1.2)

- [Compiler and Executor (4)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Compiler-and-Executor)
- [Step and Plan Types (23)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types)
- [Ports and Decisions (23)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions)
- [Infrastructure (12)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure)
- [Errors and Recovery (17)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery)

| Symbol | Kind | Reference |
|---|---|---|
| `AbstractUseCase` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Compiler-and-Executor#abstractusecase) |
| `AbstractWorkflowResolver` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Compiler-and-Executor#abstractworkflowresolver) |
| `AlsWorkflowStepScope` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#alsworkflowstepscope) |
| `BATCH_BUILDER` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#batch_builder) |
| `currentWorkflowStep` | function | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#currentworkflowstep) |
| `DECISION_RESOLVER` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#decision_resolver) |
| `DecisionContext` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#decisioncontext) |
| `DuplicateStepKeyException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#duplicatestepkeyexception) |
| `DuplicateWorkflowKeyException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#duplicateworkflowkeyexception) |
| `EffectiveFlow` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#effectiveflow) |
| `EffectiveStep` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#effectivestep) |
| `EmptyWorkflowException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#emptyworkflowexception) |
| `ExecutionBoundary` | enum | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#executionboundary) |
| `ExecutionMode` | enum | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#executionmode) |
| `ExternalInTransactionWaiver` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#externalintransactionwaiver) |
| `flattenSteps` | function | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#flattensteps) |
| `FlowStepOverride` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#flowstepoverride) |
| `getWorkflowErrorResponse` | function | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#getworkflowerrorresponse) |
| `IBatchBuilder` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#ibatchbuilder) |
| `IDecisionResolver` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#idecisionresolver) |
| `InvalidStepMetadataException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#invalidstepmetadataexception) |
| `ISchemaResolver` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#ischemaresolver) |
| `isErrorLogged` | function | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#iserrorlogged) |
| `IStepRegistry` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#istepregistry) |
| `isWorkflowPlan` | function | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#isworkflowplan) |
| `ITransitionResolver` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#itransitionresolver) |
| `markErrorLogged` | function | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#markerrorlogged) |
| `Navigation` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#navigation) |
| `NestWorkflowLogger` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#nestworkflowlogger) |
| `OutboxWorkflowAdapter` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#outboxworkflowadapter) |
| `PinnedPrismaClient` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#pinnedprismaclient) |
| `PinnedPrismaClientPool` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#pinnedprismaclientpool) |
| `PrismaWorkflowTransactionManager` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#prismaworkflowtransactionmanager) |
| `SCHEMA_RESOLVER` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#schema_resolver) |
| `SkipCondition` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#skipcondition) |
| `STEP_REGISTRY` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#step_registry) |
| `StepCapability` | enum | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#stepcapability) |
| `StepControlAction` | enum | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#stepcontrolaction) |
| `StepControlException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#stepcontrolexception) |
| `StepExecutionException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#stepexecutionexception) |
| `StepRegistry` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#stepregistry) |
| `StepResult` | enum | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#stepresult) |
| `StepRetryPolicy` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#stepretrypolicy) |
| `StepTimeoutException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#steptimeoutexception) |
| `StepTimeoutPolicy` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#steptimeoutpolicy) |
| `TransactionClient` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#transactionclient) |
| `TRANSITION_RESOLVER` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#transition_resolver) |
| `TransitionAction` | enum | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#transitionaction) |
| `TransitionContext` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#transitioncontext) |
| `TransitionResult` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#transitionresult) |
| `UnknownWorkflowException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#unknownworkflowexception) |
| `UNREVIEWED_EXTERNAL_IN_TRANSACTION` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#unreviewed_external_in_transaction) |
| `WORKFLOW_COMPENSATION_FAILED` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#workflow_compensation_failed) |
| `WORKFLOW_LOGGER` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflow_logger) |
| `WORKFLOW_OUTBOX` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflow_outbox) |
| `WORKFLOW_STEP_SCOPE` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflow_step_scope) |
| `WORKFLOW_STEP_TIMED_OUT` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#workflow_step_timed_out) |
| `WORKFLOW_TRANSACTION_MANAGER` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflow_transaction_manager) |
| `WorkflowBaseException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#workflowbaseexception) |
| `WorkflowBatch` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflowbatch) |
| `WorkflowCompiler` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Compiler-and-Executor#workflowcompiler) |
| `WorkflowDefinition` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#workflowdefinition) |
| `WorkflowErrorCode` | enum | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#workflowerrorcode) |
| `WorkflowErrorCodeMap` | constant | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#workflowerrorcodemap) |
| `WorkflowException` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery#workflowexception) |
| `WorkflowExecutor` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Compiler-and-Executor#workflowexecutor) |
| `WorkflowLogger` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflowlogger) |
| `WorkflowModule` | class | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#workflowmodule) |
| `WorkflowModuleOptions` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#workflowmoduleoptions) |
| `WorkflowOutbox` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflowoutbox) |
| `WorkflowOutboxMessage` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflowoutboxmessage) |
| `WorkflowOutboxService` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure#workflowoutboxservice) |
| `WorkflowPlan` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#workflowplan) |
| `WorkflowStep` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#workflowstep) |
| `WorkflowStepMetadata` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#workflowstepmetadata) |
| `WorkflowStepOrPlan` | type | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types#workflowsteporplan) |
| `WorkflowStepRef` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflowstepref) |
| `WorkflowStepScope` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflowstepscope) |
| `WorkflowTransactionManager` | interface | [Signature](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions#workflowtransactionmanager) |
