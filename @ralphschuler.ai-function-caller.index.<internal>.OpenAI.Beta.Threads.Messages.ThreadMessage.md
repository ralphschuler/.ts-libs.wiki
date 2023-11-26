# Interface: ThreadMessage

[Threads](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads).[Messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages).ThreadMessage

Represents a message within a
[thread](https://platform.openai.com/docs/api-reference/threads).

## Table of contents

### Properties

- [assistant\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#assistant_id)
- [content](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#content)
- [created\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#created_at)
- [file\_ids](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#file_ids)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#id)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#metadata)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#object)
- [role](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#role)
- [run\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#run_id)
- [thread\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.ThreadMessage#thread_id)

## Properties

### assistant\_id

• **assistant\_id**: ``null`` \| `string`

If applicable, the ID of the
[assistant](https://platform.openai.com/docs/api-reference/assistants) that
authored this message.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:138

___

### content

• **content**: ([`MessageContentImageFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentImageFile) \| [`MessageContentText`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentText))[]

The content of the message in array of text and/or images.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:142

___

### created\_at

• **created\_at**: `number`

The Unix timestamp (in seconds) for when the message was created.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:146

___

### file\_ids

• **file\_ids**: `string`[]

A list of [file](https://platform.openai.com/docs/api-reference/files) IDs that
the assistant should use. Useful for tools like retrieval and code_interpreter
that can access files. A maximum of 10 files can be attached to a message.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:152

___

### id

• **id**: `string`

The identifier, which can be referenced in API endpoints.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:132

___

### metadata

• **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:159

___

### object

• **object**: ``"thread.message"``

The object type, which is always `thread.message`.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:163

___

### role

• **role**: ``"assistant"`` \| ``"user"``

The entity that produced the message. One of `user` or `assistant`.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:167

___

### run\_id

• **run\_id**: ``null`` \| `string`

If applicable, the ID of the
[run](https://platform.openai.com/docs/api-reference/runs) associated with the
authoring of this message.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:173

___

### thread\_id

• **thread\_id**: `string`

The [thread](https://platform.openai.com/docs/api-reference/threads) ID that
this message belongs to.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:178
