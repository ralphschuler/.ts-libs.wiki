# Interface: LastError

[Runs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs).[Run](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run).LastError

The last error associated with this run. Will be `null` if there are no errors.

## Table of contents

### Properties

- [code](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.LastError#code)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Runs.Run.LastError#message)

## Properties

### code

• **code**: ``"server_error"`` \| ``"rate_limit_exceeded"``

One of `server_error` or `rate_limit_exceeded`.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:179

___

### message

• **message**: `string`

A human-readable description of the error.

#### Defined in

node_modules/openai/resources/beta/threads/runs/runs.d.ts:183
