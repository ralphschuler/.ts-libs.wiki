# Interface: ToolCallsStepDetails

[Runs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs).[Steps](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps).ToolCallsStepDetails

Details of the tool call.

## Table of contents

### Properties

- [tool\_calls](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.ToolCallsStepDetails#tool_calls)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.ToolCallsStepDetails#type)

## Properties

### tool\_calls

• **tool\_calls**: ([`CodeToolCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.CodeToolCall) \| [`FunctionToolCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.FunctionToolCall) \| [`RetrievalToolCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RetrievalToolCall))[]

An array of tool calls the run step was involved in. These can be associated
with one of three types of tools: `code_interpreter`, `retrieval`, or
`function`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:253

___

### type

• **type**: ``"tool_calls"``

Always `tool_calls`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:257
