# Interface: Choice

[Edits](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits).[Edit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit).Choice

## Table of contents

### Properties

- [finish\_reason](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit.Choice#finish_reason)
- [index](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit.Choice#index)
- [text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit.Choice#text)

## Properties

### finish\_reason

• **finish\_reason**: ``"length"`` \| ``"stop"``

The reason the model stopped generating tokens. This will be `stop` if the model
hit a natural stop point or a provided stop sequence, `length` if the maximum
number of tokens specified in the request was reached, or `content_filter` if
content was omitted due to a flag from our content filters.

#### Defined in

node_modules/openai/resources/edits.d.ts:41

___

### index

• **index**: `number`

The index of the choice in the list of choices.

#### Defined in

node_modules/openai/resources/edits.d.ts:45

___

### text

• **text**: `string`

The edited result.

#### Defined in

node_modules/openai/resources/edits.d.ts:49
