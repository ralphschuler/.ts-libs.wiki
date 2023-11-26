# Interface: CodeToolCall

[Runs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs).[Steps](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps).CodeToolCall

Details of the Code Interpreter tool call the run step was involved in.

## Table of contents

### Properties

- [code\_interpreter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall#code_interpreter)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall#id)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall#type)

## Properties

### code\_interpreter

• **code\_interpreter**: [`CodeInterpreter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall.CodeInterpreter)

The Code Interpreter tool call definition.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:29

___

### id

• **id**: `string`

The ID of the tool call.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:25

___

### type

• **type**: ``"code_interpreter"``

The type of tool call. This is always going to be `code_interpreter` for this
type of tool call.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:34
