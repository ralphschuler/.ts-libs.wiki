# Interface: CompletionChoice

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Completions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions).CompletionChoice

## Table of contents

### Properties

- [finish\_reason](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionChoice#finish_reason)
- [index](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionChoice#index)
- [logprobs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionChoice#logprobs)
- [text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionChoice#text)

## Properties

### finish\_reason

• **finish\_reason**: ``"length"`` \| ``"stop"`` \| ``"content_filter"``

The reason the model stopped generating tokens. This will be `stop` if the model
hit a natural stop point or a provided stop sequence, `length` if the maximum
number of tokens specified in the request was reached, or `content_filter` if
content was omitted due to a flag from our content filters.

#### Defined in

node_modules/openai/resources/completions.d.ts:58

___

### index

• **index**: `number`

#### Defined in

node_modules/openai/resources/completions.d.ts:59

___

### logprobs

• **logprobs**: ``null`` \| [`Logprobs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionChoice.Logprobs)

#### Defined in

node_modules/openai/resources/completions.d.ts:60

___

### text

• **text**: `string`

#### Defined in

node_modules/openai/resources/completions.d.ts:61
