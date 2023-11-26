# Interface: ChatCompletionSnapshot

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ChatCompletionSnapshot

Represents a streamed chunk of a chat completion response returned by model,
based on the provided input.

## Table of contents

### Properties

- [choices](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionSnapshot#choices)
- [created](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionSnapshot#created)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionSnapshot#id)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionSnapshot#model)

## Properties

### choices

• **choices**: [`Choice`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionSnapshot.Choice)[]

A list of chat completion choices. Can be more than one if `n` is greater
than 1.

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:42

___

### created

• **created**: `number`

The Unix timestamp (in seconds) of when the chat completion was created.

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:46

___

### id

• **id**: `string`

A unique identifier for the chat completion.

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:37

___

### model

• **model**: `string`

The model to generate the completion.

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:50
