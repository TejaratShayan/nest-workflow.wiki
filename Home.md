# Workflow Wiki

In-process workflow compilation, execution, transaction boundaries, controlled retry and compensation.

**Package:** `@nest-infra/workflow` · **Documented version:** `0.1.2` · MIT

[npm package](https://www.npmjs.com/package/@nest-infra/workflow) · [Source](https://github.com/TejaratShayan/nest-workflow) · [Release tag](https://github.com/TejaratShayan/nest-workflow/tree/v0.1.2)

## Start here

- [Install](https://github.com/TejaratShayan/nest-workflow/wiki/Guide-Install)
- [Concepts and execution flow](https://github.com/TejaratShayan/nest-workflow/wiki/Guide-Concepts-and-execution-flow)
- [Complete read-only example](https://github.com/TejaratShayan/nest-workflow/wiki/Guide-Complete-read-only-example)
- [Step metadata](https://github.com/TejaratShayan/nest-workflow/wiki/Guide-Step-metadata)
- [Production NestJS adapters](https://github.com/TejaratShayan/nest-workflow/wiki/Guide-Production-NestJS-adapters)
- [Conditional and dynamic workflows](https://github.com/TejaratShayan/nest-workflow/wiki/Guide-Conditional-and-dynamic-workflows)
- [Errors, observability and testing](https://github.com/TejaratShayan/nest-workflow/wiki/Guide-Errors-observability-and-testing)
- [Troubleshooting](https://github.com/TejaratShayan/nest-workflow/wiki/Guide-Troubleshooting)
- [Development](https://github.com/TejaratShayan/nest-workflow/wiki/Guide-Development)

## Architecture and internals

- [Deep dive](https://github.com/TejaratShayan/nest-workflow/wiki/Deep-Dive)
- [Implementation scenarios and acceptance tests](https://github.com/TejaratShayan/nest-workflow/wiki/Implementation-Scenarios)

## API reference

**79 public exports** (runtime and type-only).

- [Complete alphabetical API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
- [Compiler and Executor (4)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Compiler-and-Executor)
- [Step and Plan Types (23)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Step-and-Plan-Types)
- [Ports and Decisions (23)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Ports-and-Decisions)
- [Infrastructure (12)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Infrastructure)
- [Errors and Recovery (17)](https://github.com/TejaratShayan/nest-workflow/wiki/API-Errors-and-Recovery)

## Related packages

- [exception](https://github.com/TejaratShayan/nest-exception/wiki)
- [prisma-generator](https://github.com/TejaratShayan/nest-prisma-generator/wiki)
- [logger](https://github.com/TejaratShayan/nest-logger/wiki)
- [Combined integration guide](https://github.com/TejaratShayan/nest-workflow/blob/main/docs/integration.md)

## Scope

These pages document the actual released contracts and important limitations. Host-specific infrastructure, authorization, persistence, deployment, and integration tests remain the consumer responsibility. API signatures are version-pinned; examples described as fragments require the surrounding application wiring.
