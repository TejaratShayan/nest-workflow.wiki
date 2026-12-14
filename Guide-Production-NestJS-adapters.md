# Production NestJS adapters

WorkflowModule.register({ imports, providers, global }) accepts ordinary NestJS providers. Bind WORKFLOW_TRANSACTION_MANAGER and WORKFLOW_OUTBOX to your infrastructure. Default WORKFLOW_LOGGER uses Nest Logger; WORKFLOW_STEP_SCOPE uses AsyncLocalStorage and STEP_REGISTRY stores step instances by workflow/step key.

Prisma integration uses PrismaWorkflowTransactionManager(pool, transactionContext). Inject the pinned pool exported by @nest-infra/prisma-generator; use its same exported transactionContext in all repositories. A pinned client is backed by exactly one connection. Do not replace it with a normal multi-connection pool or an interactive callback transaction: explicit BEGIN/COMMIT and early boundaries require connection affinity.

OutboxWorkflowAdapter adapts a host service with create({ type, payload, maxRetries? }) -> Promise<{id:string}> and flushSync(message, handler) -> Promise<void>. The host implements durable storage, retries, handler dispatch, duplicate prevention, restart recovery and cleanup. The package does not ship a ready-made database outbox or a separate worker. Use an explicit fail-closed outbox for a simple synchronous workflow that does not use recorded external effects. The compiler rejects Async steps; this adapter supports recorded external calls and recovery records, not a general async step scheduler.

[Combined implementation](https://github.com/TejaratShayan/nest-workflow/blob/main/docs/integration.md) shows concrete module wiring with Prisma and Logger.

---
[Home](https://github.com/TejaratShayan/nest-workflow/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
