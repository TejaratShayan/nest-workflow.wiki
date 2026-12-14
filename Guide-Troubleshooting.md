# Troubleshooting

| Symptom | Check |
|---|---|
| Nest cannot resolve transaction/outbox provider | Bind both exported tokens in WorkflowModule.register. |
| Duplicate workflow key | Register once during module initialization. |
| Slow step holds connection | Use NoTransaction and review compensation semantics. |
| Async step rejected | The current compiler rejects Async metadata; use synchronous steps or implement a separate durable worker in the host. |
| State lost after restart | This executor is in-process; implement durable state/recovery if required. |
| Error not mapped to the application's contract | Implement the application's exception mapping. |

---
[Home](https://github.com/TejaratShayan/nest-workflow/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
