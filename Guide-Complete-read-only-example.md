# Complete read-only example

The example has no database or outbox; the adapters deliberately fail if a step accidentally requires either. Do not use these adapters for write workflows.

```ts
import 'reflect-metadata';
import { Injectable, Module, OnModuleInit } from '@nestjs/common';
import {
  WorkflowModule, WorkflowCompiler, WorkflowExecutor, WorkflowDefinition,
  ExecutionBoundary, StepCapability, WORKFLOW_TRANSACTION_MANAGER,
  WORKFLOW_OUTBOX, AbstractUseCase,
} from '@nest-infra/workflow';

type Input = { name: string };
type State = { name: string; greeting: string };

const greetingWorkflow: WorkflowDefinition<Input, State> = {
  key: 'greet',
  createInitialState: () => ({ name: '', greeting: '' }),
  steps: [
    {
      metadata: {
        key: 'normalize', name: 'Normalize name', version: 1,
        capability: StepCapability.Validate,
        boundary: ExecutionBoundary.NoTransaction,
      },
      async execute(input, state) {
        state.name = input.name.trim();
        if (!state.name) throw new Error('Name is required');
      },
    },
    {
      metadata: {
        key: 'greet', name: 'Build greeting', version: 1,
        capability: StepCapability.Read,
        boundary: ExecutionBoundary.NoTransaction,
      },
      async execute(_input, state) {
        state.greeting = 'Hello ' + state.name;
      },
    },
  ],
};

@Injectable()
export class GreetingUseCase
  extends AbstractUseCase<Input, State> implements OnModuleInit {
  constructor(
    private readonly compiler: WorkflowCompiler,
    private readonly executor: WorkflowExecutor,
  ) { super(); }

  onModuleInit() {
    this.compiler.register(greetingWorkflow);
    this.compiler.compile<Input, State>('greet');
  }

  execute(input: Input): Promise<State> {
    return this.executor.execute(
      this.compiler.compile<Input, State>('greet'), input,
    );
  }
}

const forbidden = async (): Promise<never> => {
  throw new Error('Database transactions and outbox are disabled');
};

@Module({
  imports: [WorkflowModule.register({
    providers: [
      {
        provide: WORKFLOW_TRANSACTION_MANAGER,
        useValue: {
          runWithoutTransaction: <T>(fn: () => Promise<T>) => fn(),
          runInTransaction: forbidden,
        },
      },
      {
        provide: WORKFLOW_OUTBOX,
        useValue: { enqueue: forbidden, dispatchSync: forbidden },
      },
    ],
  })],
  providers: [GreetingUseCase],
  exports: [GreetingUseCase],
})
export class GreetingModule {}
```

Import GreetingModule in the root module and inject GreetingUseCase in a controller. Calling execute({ name: ' Ada ' }) returns { name: 'Ada', greeting: 'Hello Ada' }. Register each definition once, not for each request. Register WorkflowModule once for the application; it is global by default (global: false opts out). AbstractUseCase itself is a lightweight typed base class; it does not automatically compile/execute a workflow.

---
[Home](https://github.com/TejaratShayan/nest-workflow/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
