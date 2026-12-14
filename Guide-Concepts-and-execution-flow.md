# Concepts and execution flow

```text
Controller/resolver -> Application use case
                     -> WorkflowCompiler.compile(key)
                     -> WorkflowExecutor.execute(plan, input, overrides?)
                     -> ordered step groups
                         -> host transaction / no-transaction adapter
                         -> step execution + retry / timeout
                         -> optional recorded external call / recovery outbox
                     -> resulting state or exception
```

A step has metadata, an asynchronous execute(request, state) method and an optional compensate(request, state). Input is read-only by convention/type; state is created for each execution. Keep business logic and dependencies in your application, and use state for intermediate results rather than global variables. Compilation validates definitions, rejects duplicate and unknown keys, and produces an immutable plan.

---
[Home](https://github.com/TejaratShayan/nest-workflow/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
