# Interface: Assistant

[Beta](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta).[Assistants](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants).Assistant

Represents an `assistant` that can call the model and use tools.

## Table of contents

### Properties

- [created\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#created_at)
- [description](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#description)
- [file\_ids](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#file_ids)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#id)
- [instructions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#instructions)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#metadata)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#model)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#name)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#object)
- [tools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant#tools)

## Properties

### created\_at

• **created\_at**: `number`

The Unix timestamp (in seconds) for when the assistant was created.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:44

___

### description

• **description**: ``null`` \| `string`

The description of the assistant. The maximum length is 512 characters.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:48

___

### file\_ids

• **file\_ids**: `string`[]

A list of [file](https://platform.openai.com/docs/api-reference/files) IDs
attached to this assistant. There can be a maximum of 20 files attached to the
assistant. Files are ordered by their creation date in ascending order.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:54

___

### id

• **id**: `string`

The identifier, which can be referenced in API endpoints.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:40

___

### instructions

• **instructions**: ``null`` \| `string`

The system instructions that the assistant uses. The maximum length is 32768
characters.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:59

___

### metadata

• **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:66

___

### model

• **model**: `string`

ID of the model to use. You can use the
[List models](https://platform.openai.com/docs/api-reference/models/list) API to
see all of your available models, or see our
[Model overview](https://platform.openai.com/docs/models/overview) for
descriptions of them.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:74

___

### name

• **name**: ``null`` \| `string`

The name of the assistant. The maximum length is 256 characters.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:78

___

### object

• **object**: ``"assistant"``

The object type, which is always `assistant`.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:82

___

### tools

• **tools**: ([`CodeInterpreter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant.CodeInterpreter) \| [`Retrieval`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant.Retrieval) \| [`Function`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant.Function))[]

A list of tool enabled on the assistant. There can be a maximum of 128 tools per
assistant. Tools can be of types `code_interpreter`, `retrieval`, or `function`.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:87
