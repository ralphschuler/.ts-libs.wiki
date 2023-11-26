# Interface: AssistantCreateParams

[Beta](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta).[Assistants](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants).AssistantCreateParams

## Table of contents

### Properties

- [description](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams#description)
- [file\_ids](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams#file_ids)
- [instructions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams#instructions)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams#metadata)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams#model)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams#name)
- [tools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams#tools)

## Properties

### description

• `Optional` **description**: ``null`` \| `string`

The description of the assistant. The maximum length is 512 characters.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:127

___

### file\_ids

• `Optional` **file\_ids**: `string`[]

A list of [file](https://platform.openai.com/docs/api-reference/files) IDs
attached to this assistant. There can be a maximum of 20 files attached to the
assistant. Files are ordered by their creation date in ascending order.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:133

___

### instructions

• `Optional` **instructions**: ``null`` \| `string`

The system instructions that the assistant uses. The maximum length is 32768
characters.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:138

___

### metadata

• `Optional` **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:145

___

### model

• **model**: `string`

ID of the model to use. You can use the
[List models](https://platform.openai.com/docs/api-reference/models/list) API to
see all of your available models, or see our
[Model overview](https://platform.openai.com/docs/models/overview) for
descriptions of them.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:123

___

### name

• `Optional` **name**: ``null`` \| `string`

The name of the assistant. The maximum length is 256 characters.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:149

___

### tools

• `Optional` **tools**: ([`AssistantToolsCode`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams.AssistantToolsCode) \| [`AssistantToolsRetrieval`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams.AssistantToolsRetrieval) \| [`AssistantToolsFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantCreateParams.AssistantToolsFunction))[]

A list of tool enabled on the assistant. There can be a maximum of 128 tools per
assistant. Tools can be of types `code_interpreter`, `retrieval`, or `function`.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:154
