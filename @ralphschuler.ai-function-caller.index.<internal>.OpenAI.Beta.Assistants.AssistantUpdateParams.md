# Interface: AssistantUpdateParams

[Beta](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta).[Assistants](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants).AssistantUpdateParams

## Table of contents

### Properties

- [description](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams#description)
- [file\_ids](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams#file_ids)
- [instructions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams#instructions)
- [metadata](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams#metadata)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams#model)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams#name)
- [tools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams#tools)

## Properties

### description

• `Optional` **description**: ``null`` \| `string`

The description of the assistant. The maximum length is 512 characters.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:181

___

### file\_ids

• `Optional` **file\_ids**: `string`[]

A list of [File](https://platform.openai.com/docs/api-reference/files) IDs
attached to this assistant. There can be a maximum of 20 files attached to the
assistant. Files are ordered by their creation date in ascending order. If a
file was previosuly attached to the list but does not show up in the list, it
will be deleted from the assistant.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:189

___

### instructions

• `Optional` **instructions**: ``null`` \| `string`

The system instructions that the assistant uses. The maximum length is 32768
characters.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:194

___

### metadata

• `Optional` **metadata**: `unknown`

Set of 16 key-value pairs that can be attached to an object. This can be useful
for storing additional information about the object in a structured format. Keys
can be a maximum of 64 characters long and values can be a maxium of 512
characters long.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:201

___

### model

• `Optional` **model**: `string`

ID of the model to use. You can use the
[List models](https://platform.openai.com/docs/api-reference/models/list) API to
see all of your available models, or see our
[Model overview](https://platform.openai.com/docs/models/overview) for
descriptions of them.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:209

___

### name

• `Optional` **name**: ``null`` \| `string`

The name of the assistant. The maximum length is 256 characters.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:213

___

### tools

• `Optional` **tools**: ([`AssistantToolsCode`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams.AssistantToolsCode) \| [`AssistantToolsRetrieval`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams.AssistantToolsRetrieval) \| [`AssistantToolsFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantUpdateParams.AssistantToolsFunction))[]

A list of tool enabled on the assistant. There can be a maximum of 128 tools per
assistant. Tools can be of types `code_interpreter`, `retrieval`, or `function`.

#### Defined in

node_modules/openai/resources/beta/assistants/assistants.d.ts:218
