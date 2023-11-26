# Interface: FunctionDefinition

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).FunctionDefinition

## Table of contents

### Properties

- [description](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FunctionDefinition#description)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FunctionDefinition#name)
- [parameters](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FunctionDefinition#parameters)

## Properties

### description

• `Optional` **description**: `string`

A description of what the function does, used by the model to choose when and
how to call the function.

#### Defined in

node_modules/openai/resources/shared.d.ts:22

___

### name

• **name**: `string`

The name of the function to be called. Must be a-z, A-Z, 0-9, or contain
underscores and dashes, with a maximum length of 64.

#### Defined in

node_modules/openai/resources/shared.d.ts:6

___

### parameters

• **parameters**: [`FunctionParameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#functionparameters)

The parameters the functions accepts, described as a JSON Schema object. See the
[guide](https://platform.openai.com/docs/guides/gpt/function-calling) for
examples, and the
[JSON Schema reference](https://json-schema.org/understanding-json-schema/) for
documentation about the format.

To describe a function that accepts no parameters, provide the value
`{"type": "object", "properties": {}}`.

#### Defined in

node_modules/openai/resources/shared.d.ts:17
