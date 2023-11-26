# Interface: ChatCompletion

[Chat](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat).[Completions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions).ChatCompletion

Represents a chat completion response returned by model, based on the provided
input.

## Table of contents

### Properties

- [choices](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion#choices)
- [created](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion#created)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion#id)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion#model)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion#object)
- [system\_fingerprint](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion#system_fingerprint)
- [usage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion#usage)

## Properties

### choices

• **choices**: [`Choice`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion.Choice)[]

A list of chat completion choices. Can be more than one if `n` is greater
than 1.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:29

___

### created

• **created**: `number`

The Unix timestamp (in seconds) of when the chat completion was created.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:33

___

### id

• **id**: `string`

A unique identifier for the chat completion.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:24

___

### model

• **model**: `string`

The model used for the chat completion.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:37

___

### object

• **object**: ``"chat.completion"``

The object type, which is always `chat.completion`.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:41

___

### system\_fingerprint

• `Optional` **system\_fingerprint**: `string`

This fingerprint represents the backend configuration that the model runs with.

Can be used in conjunction with the `seed` request parameter to understand when
backend changes have been made that might impact determinism.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:48

___

### usage

• `Optional` **usage**: [`CompletionUsage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage)

Usage statistics for the completion request.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:52
