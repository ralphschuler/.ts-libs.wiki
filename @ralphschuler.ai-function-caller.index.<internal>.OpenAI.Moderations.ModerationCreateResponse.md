# Interface: ModerationCreateResponse

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Moderations](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations).ModerationCreateResponse

Represents policy compliance report by OpenAI's content moderation model against
a given input.

## Table of contents

### Properties

- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations.ModerationCreateResponse#id)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations.ModerationCreateResponse#model)
- [results](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations.ModerationCreateResponse#results)

## Properties

### id

• **id**: `string`

The unique identifier for the moderation request.

#### Defined in

node_modules/openai/resources/moderations.d.ts:146

___

### model

• **model**: `string`

The model used to generate the moderation results.

#### Defined in

node_modules/openai/resources/moderations.d.ts:150

___

### results

• **results**: [`Moderation`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations.Moderation)[]

A list of moderation objects.

#### Defined in

node_modules/openai/resources/moderations.d.ts:154
