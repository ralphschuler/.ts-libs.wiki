# Interface: MessageFile

[Messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages).[Files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files).MessageFile

A list of files attached to a `message`.

## Table of contents

### Properties

- [created\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files.MessageFile#created_at)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files.MessageFile#id)
- [message\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files.MessageFile#message_id)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files.MessageFile#object)

## Properties

### created\_at

• **created\_at**: `number`

The Unix timestamp (in seconds) for when the message file was created.

#### Defined in

node_modules/openai/resources/beta/threads/messages/files.d.ts:29

___

### id

• **id**: `string`

The identifier, which can be referenced in API endpoints.

#### Defined in

node_modules/openai/resources/beta/threads/messages/files.d.ts:25

___

### message\_id

• **message\_id**: `string`

The ID of the [message](https://platform.openai.com/docs/api-reference/messages)
that the [File](https://platform.openai.com/docs/api-reference/files) is
attached to.

#### Defined in

node_modules/openai/resources/beta/threads/messages/files.d.ts:35

___

### object

• **object**: ``"thread.message.file"``

The object type, which is always `thread.message.file`.

#### Defined in

node_modules/openai/resources/beta/threads/messages/files.d.ts:39
