# Interface: RequiredAction

[Runs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs).[Run](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run).RequiredAction

Details on the action required to continue the run. Will be `null` if no action
is required.

## Table of contents

### Properties

- [submit\_tool\_outputs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.RequiredAction#submit_tool_outputs)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.RequiredAction#type)

## Properties

### submit\_tool\_outputs

• **submit\_tool\_outputs**: [`SubmitToolOutputs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.RequiredAction.SubmitToolOutputs)

Details on the tool outputs needed for this run to continue.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:193

___

### type

• **type**: ``"submit_tool_outputs"``

For now, this is always `submit_tool_outputs`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:197
