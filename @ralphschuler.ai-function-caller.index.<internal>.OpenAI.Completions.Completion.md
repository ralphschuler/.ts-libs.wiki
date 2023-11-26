# Interface: Completion

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Completions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions).Completion

Represents a completion response from the API. Note: both the streamed and
non-streamed response objects share the same shape (unlike the chat endpoint).

## Table of contents

### Properties

- [choices](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion#choices)
- [created](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion#created)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion#id)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion#model)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion#object)
- [system\_fingerprint](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion#system_fingerprint)
- [usage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion#usage)

## Properties

### choices

• **choices**: [`CompletionChoice`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionChoice)[]

The list of completion choices the model generated for the input prompt.

#### Defined in

node_modules/openai/resources/completions.d.ts:26

___

### created

• **created**: `number`

The Unix timestamp (in seconds) of when the completion was created.

#### Defined in

node_modules/openai/resources/completions.d.ts:30

___

### id

• **id**: `string`

A unique identifier for the completion.

#### Defined in

node_modules/openai/resources/completions.d.ts:22

___

### model

• **model**: `string`

The model used for completion.

#### Defined in

node_modules/openai/resources/completions.d.ts:34

___

### object

• **object**: ``"text_completion"``

The object type, which is always "text_completion"

#### Defined in

node_modules/openai/resources/completions.d.ts:38

___

### system\_fingerprint

• `Optional` **system\_fingerprint**: `string`

This fingerprint represents the backend configuration that the model runs with.

Can be used in conjunction with the `seed` request parameter to understand when
backend changes have been made that might impact determinism.

#### Defined in

node_modules/openai/resources/completions.d.ts:45

___

### usage

• `Optional` **usage**: [`CompletionUsage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage)

Usage statistics for the completion request.

#### Defined in

node_modules/openai/resources/completions.d.ts:49
