# Interface: EditCreateParams

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Edits](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits).EditCreateParams

## Table of contents

### Properties

- [input](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.EditCreateParams#input)
- [instruction](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.EditCreateParams#instruction)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.EditCreateParams#model)
- [n](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.EditCreateParams#n)
- [temperature](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.EditCreateParams#temperature)
- [top\_p](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.EditCreateParams#top_p)

## Properties

### input

• `Optional` **input**: ``null`` \| `string`

The input text to use as a starting point for the edit.

#### Defined in

node_modules/openai/resources/edits.d.ts:65

___

### instruction

• **instruction**: `string`

The instruction that tells the model how to edit the prompt.

#### Defined in

node_modules/openai/resources/edits.d.ts:56

___

### model

• **model**: `string` & {} \| ``"text-davinci-edit-001"`` \| ``"code-davinci-edit-001"``

ID of the model to use. You can use the `text-davinci-edit-001` or
`code-davinci-edit-001` model with this endpoint.

#### Defined in

node_modules/openai/resources/edits.d.ts:61

___

### n

• `Optional` **n**: ``null`` \| `number`

How many edits to generate for the input and instruction.

#### Defined in

node_modules/openai/resources/edits.d.ts:69

___

### temperature

• `Optional` **temperature**: ``null`` \| `number`

What sampling temperature to use, between 0 and 2. Higher values like 0.8 will
make the output more random, while lower values like 0.2 will make it more
focused and deterministic.

We generally recommend altering this or `top_p` but not both.

#### Defined in

node_modules/openai/resources/edits.d.ts:77

___

### top\_p

• `Optional` **top\_p**: ``null`` \| `number`

An alternative to sampling with temperature, called nucleus sampling, where the
model considers the results of the tokens with top_p probability mass. So 0.1
means only the tokens comprising the top 10% probability mass are considered.

We generally recommend altering this or `temperature` but not both.

#### Defined in

node_modules/openai/resources/edits.d.ts:85
