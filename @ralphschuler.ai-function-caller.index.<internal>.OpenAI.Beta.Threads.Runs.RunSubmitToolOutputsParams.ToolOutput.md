# Interface: ToolOutput

[Runs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs).[RunSubmitToolOutputsParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunSubmitToolOutputsParams).ToolOutput

## Table of contents

### Properties

- [output](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunSubmitToolOutputsParams.ToolOutput#output)
- [tool\_call\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.RunSubmitToolOutputsParams.ToolOutput#tool_call_id)

## Properties

### output

• `Optional` **output**: `string`

The output of the tool call to be submitted to continue the run.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:317

___

### tool\_call\_id

• `Optional` **tool\_call\_id**: `string`

The ID of the tool call in the `required_action` object within the run object
the output is being submitted for.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:322
