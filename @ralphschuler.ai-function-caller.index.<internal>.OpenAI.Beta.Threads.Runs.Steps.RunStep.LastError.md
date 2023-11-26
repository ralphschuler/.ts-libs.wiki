# Interface: LastError

[Steps](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps).[RunStep](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep).LastError

The last error associated with this run step. Will be `null` if there are no
errors.

## Table of contents

### Properties

- [code](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep.LastError#code)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Steps.RunStep.LastError#message)

## Properties

### code

• **code**: ``"server_error"`` \| ``"rate_limit_exceeded"``

One of `server_error` or `rate_limit_exceeded`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:237

___

### message

• **message**: `string`

A human-readable description of the error.

#### Defined in

node_modules/openai/resources/beta/threads/runs/steps.d.ts:241
