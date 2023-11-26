# Interface: CodeInterpreter

[Steps](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps).[CodeToolCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall).CodeInterpreter

The Code Interpreter tool call definition.

## Table of contents

### Properties

- [input](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall.CodeInterpreter#input)
- [outputs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall.CodeInterpreter#outputs)

## Properties

### input

• **input**: `string`

The input to the Code Interpreter tool call.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:44

___

### outputs

• **outputs**: ([`Logs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall.CodeInterpreter.Logs) \| [`Image`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall.CodeInterpreter.Image))[]

The outputs from the Code Interpreter tool call. Code Interpreter can output one
or more items, including text (`logs`) or images (`image`). Each of these are
represented by a different object type.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:50
