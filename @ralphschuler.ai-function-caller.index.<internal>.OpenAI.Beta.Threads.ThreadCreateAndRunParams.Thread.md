# Interface: Thread

[Threads](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads).[ThreadCreateAndRunParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams).Thread

If no thread is provided, an empty thread will be created.

## Table of contents

### Properties

- [messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams.Thread#messages)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams.Thread#metadata)

## Properties

### messages

• `Optional` **messages**: [`Message`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams.Thread.Message)[]

A list of [messages](https://platform.openai.com/docs/api-reference/messages) to
start the thread with.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:157

___

### metadata

• `Optional` **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:164
