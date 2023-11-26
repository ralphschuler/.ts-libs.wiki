# Interface: RequiredActionFunctionToolCall

[Threads](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads).[Runs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs).RequiredActionFunctionToolCall

Tool call objects

## Table of contents

### Properties

- [function](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RequiredActionFunctionToolCall#function)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RequiredActionFunctionToolCall#id)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RequiredActionFunctionToolCall#type)

## Properties

### function

• **function**: [`Function`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RequiredActionFunctionToolCall.Function)

The function definition.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:54

___

### id

• **id**: `string`

The ID of the tool call. This ID must be referenced when you submit the tool
outputs in using the
[Submit tool outputs to run](https://platform.openai.com/docs/api-reference/runs/submitToolOutputs)
endpoint.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:50

___

### type

• **type**: ``"function"``

The type of tool call the output is required for. For now, this is always
`function`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:59
