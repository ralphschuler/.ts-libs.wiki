# Interface: Thread

[Beta](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta).[Threads](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads).Thread

Represents a thread that contains
[messages](https://platform.openai.com/docs/api-reference/messages).

## Table of contents

### Properties

- [created\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Thread#created_at)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Thread#id)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Thread#metadata)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Thread#object)

## Properties

### created\_at

• **created\_at**: `number`

The Unix timestamp (in seconds) for when the thread was created.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:44

___

### id

• **id**: `string`

The identifier, which can be referenced in API endpoints.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:40

___

### metadata

• **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:51

___

### object

• **object**: ``"thread"``

The object type, which is always `thread`.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:55
