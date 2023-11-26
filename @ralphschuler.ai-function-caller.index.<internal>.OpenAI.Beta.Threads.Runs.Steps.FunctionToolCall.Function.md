# Interface: Function

[Steps](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps).[FunctionToolCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.FunctionToolCall).Function

The definition of the function that was called.

## Table of contents

### Properties

- [arguments](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.FunctionToolCall.Function#arguments)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.FunctionToolCall.Function#name)
- [output](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.FunctionToolCall.Function#output)

## Properties

### arguments

• **arguments**: `string`

The arguments passed to the function.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:107

___

### name

• **name**: `string`

The name of the function.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:111

___

### output

• **output**: ``null`` \| `string`

The output of the function. This will be `null` if the outputs have not been
[submitted](https://platform.openai.com/docs/api-reference/runs/submitToolOutputs)
yet.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:117
