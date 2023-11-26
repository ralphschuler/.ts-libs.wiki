# Interface: RunStep

[Runs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs).[Steps](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps).RunStep

Represents a step in execution of a run.

## Table of contents

### Properties

- [assistant\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#assistant_id)
- [cancelled\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#cancelled_at)
- [completed\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#completed_at)
- [created\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#created_at)
- [expired\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#expired_at)
- [failed\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#failed_at)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#id)
- [last\_error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#last_error)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#metadata)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#object)
- [run\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#run_id)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#status)
- [step\_details](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#step_details)
- [thread\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#thread_id)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep#type)

## Properties

### assistant\_id

• **assistant\_id**: `string`

The ID of the
[assistant](https://platform.openai.com/docs/api-reference/assistants)
associated with the run step.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:166

___

### cancelled\_at

• **cancelled\_at**: ``null`` \| `number`

The Unix timestamp (in seconds) for when the run step was cancelled.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:170

___

### completed\_at

• **completed\_at**: ``null`` \| `number`

The Unix timestamp (in seconds) for when the run step completed.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:174

___

### created\_at

• **created\_at**: `number`

The Unix timestamp (in seconds) for when the run step was created.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:178

___

### expired\_at

• **expired\_at**: ``null`` \| `number`

The Unix timestamp (in seconds) for when the run step expired. A step is
considered expired if the parent run is expired.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:183

___

### failed\_at

• **failed\_at**: ``null`` \| `number`

The Unix timestamp (in seconds) for when the run step failed.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:187

___

### id

• **id**: `string`

The identifier of the run step, which can be referenced in API endpoints.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:160

___

### last\_error

• **last\_error**: ``null`` \| [`LastError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep.LastError)

The last error associated with this run step. Will be `null` if there are no
errors.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:192

___

### metadata

• **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:199

___

### object

• **object**: ``"thread.run.step"``

The object type, which is always `thread.run.step``.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:203

___

### run\_id

• **run\_id**: `string`

The ID of the [run](https://platform.openai.com/docs/api-reference/runs) that
this run step is a part of.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:208

___

### status

• **status**: ``"in_progress"`` \| ``"cancelled"`` \| ``"failed"`` \| ``"completed"`` \| ``"expired"``

The status of the run step, which can be either `in_progress`, `cancelled`,
`failed`, `completed`, or `expired`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:213

___

### step\_details

• **step\_details**: [`MessageCreationStepDetails`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.MessageCreationStepDetails) \| [`ToolCallsStepDetails`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.ToolCallsStepDetails)

The details of the run step.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:217

___

### thread\_id

• **thread\_id**: `string`

The ID of the [thread](https://platform.openai.com/docs/api-reference/threads)
that was run.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:222

___

### type

• **type**: ``"tool_calls"`` \| ``"message_creation"``

The type of run step, which can be either `message_creation` or `tool_calls`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:226
