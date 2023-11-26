# Interface: Run

[Threads](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads).[Runs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs).Run

Represents an execution run on a
[thread](https://platform.openai.com/docs/api-reference/threads).

## Table of contents

### Properties

- [assistant\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#assistant_id)
- [cancelled\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#cancelled_at)
- [completed\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#completed_at)
- [created\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#created_at)
- [expires\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#expires_at)
- [failed\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#failed_at)
- [file\_ids](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#file_ids)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#id)
- [instructions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#instructions)
- [last\_error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#last_error)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#metadata)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#model)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#object)
- [required\_action](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#required_action)
- [started\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#started_at)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#status)
- [thread\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#thread_id)
- [tools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run#tools)

## Properties

### assistant\_id

• **assistant\_id**: `string`

The ID of the
[assistant](https://platform.openai.com/docs/api-reference/assistants) used for
execution of this run.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:90

___

### cancelled\_at

• **cancelled\_at**: ``null`` \| `number`

The Unix timestamp (in seconds) for when the run was cancelled.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:94

___

### completed\_at

• **completed\_at**: ``null`` \| `number`

The Unix timestamp (in seconds) for when the run was completed.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:98

___

### created\_at

• **created\_at**: `number`

The Unix timestamp (in seconds) for when the run was created.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:102

___

### expires\_at

• **expires\_at**: `number`

The Unix timestamp (in seconds) for when the run will expire.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:106

___

### failed\_at

• **failed\_at**: ``null`` \| `number`

The Unix timestamp (in seconds) for when the run failed.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:110

___

### file\_ids

• **file\_ids**: `string`[]

The list of [File](https://platform.openai.com/docs/api-reference/files) IDs the
[assistant](https://platform.openai.com/docs/api-reference/assistants) used for
this run.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:116

___

### id

• **id**: `string`

The identifier, which can be referenced in API endpoints.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:84

___

### instructions

• **instructions**: `string`

The instructions that the
[assistant](https://platform.openai.com/docs/api-reference/assistants) used for
this run.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:122

___

### last\_error

• **last\_error**: ``null`` \| [`LastError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.LastError)

The last error associated with this run. Will be `null` if there are no errors.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:126

___

### metadata

• **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:133

___

### model

• **model**: `string`

The model that the
[assistant](https://platform.openai.com/docs/api-reference/assistants) used for
this run.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:139

___

### object

• **object**: ``"thread.run"``

The object type, which is always `thread.run`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:143

___

### required\_action

• **required\_action**: ``null`` \| [`RequiredAction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.RequiredAction)

Details on the action required to continue the run. Will be `null` if no action
is required.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:148

___

### started\_at

• **started\_at**: ``null`` \| `number`

The Unix timestamp (in seconds) for when the run was started.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:152

___

### status

• **status**: ``"in_progress"`` \| ``"cancelled"`` \| ``"failed"`` \| ``"completed"`` \| ``"expired"`` \| ``"queued"`` \| ``"requires_action"`` \| ``"cancelling"``

The status of the run, which can be either `queued`, `in_progress`,
`requires_action`, `cancelling`, `cancelled`, `failed`, `completed`, or
`expired`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:158

___

### thread\_id

• **thread\_id**: `string`

The ID of the [thread](https://platform.openai.com/docs/api-reference/threads)
that was executed on as a part of this run.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:163

___

### tools

• **tools**: ([`AssistantToolsCode`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.AssistantToolsCode) \| [`AssistantToolsRetrieval`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.AssistantToolsRetrieval) \| [`AssistantToolsFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.AssistantToolsFunction))[]

The list of tools that the
[assistant](https://platform.openai.com/docs/api-reference/assistants) used for
this run.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:169
