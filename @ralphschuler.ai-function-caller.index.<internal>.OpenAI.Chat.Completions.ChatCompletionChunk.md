# Interface: ChatCompletionChunk

[Chat](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat).[Completions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions).ChatCompletionChunk

Represents a streamed chunk of a chat completion response returned by model,
based on the provided input.

## Table of contents

### Properties

- [choices](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk#choices)
- [created](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk#created)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk#id)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk#model)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk#object)
- [system\_fingerprint](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk#system_fingerprint)

## Properties

### choices

• **choices**: [`Choice`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk.Choice)[]

A list of chat completion choices. Can be more than one if `n` is greater
than 1.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:126

___

### created

• **created**: `number`

The Unix timestamp (in seconds) of when the chat completion was created. Each
chunk has the same timestamp.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:131

___

### id

• **id**: `string`

A unique identifier for the chat completion. Each chunk has the same ID.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:121

___

### model

• **model**: `string`

The model to generate the completion.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:135

___

### object

• **object**: ``"chat.completion.chunk"``

The object type, which is always `chat.completion.chunk`.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:139

___

### system\_fingerprint

• `Optional` **system\_fingerprint**: `string`

This fingerprint represents the backend configuration that the model runs with.
Can be used in conjunction with the `seed` request parameter to understand when
backend changes have been made that might impact determinism.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:145
