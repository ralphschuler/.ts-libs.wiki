# Interface: RunCreateParams

[Threads](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads).[Runs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs).RunCreateParams

## Table of contents

### Properties

- [assistant\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunCreateParams#assistant_id)
- [instructions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunCreateParams#instructions)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunCreateParams#metadata)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunCreateParams#model)
- [tools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunCreateParams#tools)

## Properties

### assistant\_id

• **assistant\_id**: `string`

The ID of the
[assistant](https://platform.openai.com/docs/api-reference/assistants) to use to
execute this run.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:236

___

### instructions

• `Optional` **instructions**: ``null`` \| `string`

Override the default system message of the assistant. This is useful for
modifying the behavior on a per-run basis.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:241

___

### metadata

• `Optional` **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:248

___

### model

• `Optional` **model**: ``null`` \| `string`

The ID of the [Model](https://platform.openai.com/docs/api-reference/models) to
be used to execute this run. If a value is provided here, it will override the
model associated with the assistant. If not, the model associated with the
assistant will be used.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:255

___

### tools

• `Optional` **tools**: ``null`` \| ([`AssistantToolsCode`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunCreateParams.AssistantToolsCode) \| [`AssistantToolsRetrieval`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunCreateParams.AssistantToolsRetrieval) \| [`AssistantToolsFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunCreateParams.AssistantToolsFunction))[]

Override the tools the assistant can use for this run. This is useful for
modifying the behavior on a per-run basis.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:260
