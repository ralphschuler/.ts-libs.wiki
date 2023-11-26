# Interface: Message

[ThreadCreateAndRunParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams).[Thread](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams.Thread).Message

## Table of contents

### Properties

- [content](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams.Thread.Message#content)
- [file\_ids](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams.Thread.Message#file_ids)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams.Thread.Message#metadata)
- [role](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.ThreadCreateAndRunParams.Thread.Message#role)

## Properties

### content

• **content**: `string`

The content of the message.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:171

___

### file\_ids

• `Optional` **file\_ids**: `string`[]

A list of [File](https://platform.openai.com/docs/api-reference/files) IDs that
the message should use. There can be a maximum of 10 files attached to a
message. Useful for tools like `retrieval` and `code_interpreter` that can
access and use files.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:183

___

### metadata

• `Optional` **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:190

___

### role

• **role**: ``"user"``

The role of the entity that is creating the message. Currently only `user` is
supported.

#### Defined in

node_modules/openai/resources/beta/threads/threads.d.ts:176
