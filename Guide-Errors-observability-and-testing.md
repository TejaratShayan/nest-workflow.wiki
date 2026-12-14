# Errors, observability and testing

StepExecutionException carries workflow and step context plus a wrapped error. Compiler errors include duplicate workflow/step keys, empty workflow and unknown workflow. Map to the consumer's HTTP/GraphQL contract at the boundary, retaining useful correlation and not exposing raw exception internals. Workflow has its own WorkflowBaseException, not the same base class as @nest-infra/exception.

currentWorkflowStep() returns the active workflowKey and stepKey when using AlsWorkflowStepScope. Pass it to Prisma configureHistoryStepResolver. Workflow logging and request logging are separate concerns.

Test compilation and every business step; test happy path, rollback, nested boundaries, commit-before compensation, idempotency, external deadlines, restart and outbox failures in the actual infrastructure. This release has 106 package tests; real database/outbox integration remains a host acceptance requirement.

---
[Home](https://github.com/TejaratShayan/nest-workflow/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
