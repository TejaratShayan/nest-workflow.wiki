# Conditional and dynamic workflows

Pass an array of FlowStepOverride as the third execute argument:

```ts
import { StepControlAction, FlowStepOverride } from '@nest-infra/workflow';

const overrides: FlowStepOverride[] = [{
  stepKey: 'greet',
  stepOrder: 2,
  required: true,
  skipCondition: { field: 'input.name', op: 'eq', value: 'skip' },
  onSkip: StepControlAction.Skip,
  onFail: StepControlAction.Fail,
}];
```

Supported comparisons: eq, neq, gt, gte, lt, lte, in, nin. Overrides are ordered first, remaining steps retain original order; unknown step overrides are ignored in this version. Optional failure can skip, and Complete can terminate the flow early. Validate user-supplied override configurations in the host; never allow untrusted input to bypass required business/security checks.

For metadata-driven decisions, AbstractWorkflowResolver.resolve(payload, productId, chainId?) combines host ISchemaResolver, IBatchBuilder and IDecisionResolver with WorkflowExecutor, running batches and applying navigation decisions. StepRegistry, navigation and batch value objects are exported. The host owns the schema, decision logic, versioning and authorization. This is not a BPMN engine or durable scheduler.

---
[Home](https://github.com/TejaratShayan/nest-workflow/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
