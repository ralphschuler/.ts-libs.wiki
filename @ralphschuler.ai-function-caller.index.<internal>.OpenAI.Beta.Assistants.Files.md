# Class: Files

[Beta](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta).[Assistants](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants).Files

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Files`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files#_client)

### Methods

- [create](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files#create)
- [del](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files#del)
- [list](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files#list)
- [retrieve](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files#retrieve)

## Constructors

### constructor

• **new Files**(`client`): [`Files`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Files`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files)

#### Inherited from

[APIResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource#constructor)

#### Defined in

node_modules/openai/resource.d.ts:4

## Properties

### \_client

• `Protected` **\_client**: [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI)

#### Inherited from

[APIResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource).[_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource#_client)

#### Defined in

node_modules/openai/resource.d.ts:3

## Methods

### create

▸ **create**(`assistantId`, `body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>

Create an assistant file by attaching a
[File](https://platform.openai.com/docs/api-reference/files) to an
[assistant](https://platform.openai.com/docs/api-reference/assistants).

#### Parameters

| Name | Type |
| :------ | :------ |
| `assistantId` | `string` |
| `body` | [`FileCreateParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.FileCreateParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>

#### Defined in

node_modules/openai/resources/beta/assistants/files.d.ts:11

___

### del

▸ **del**(`assistantId`, `fileId`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FileDeleteResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.FileDeleteResponse)\>

Delete an assistant file.

#### Parameters

| Name | Type |
| :------ | :------ |
| `assistantId` | `string` |
| `fileId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FileDeleteResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.FileDeleteResponse)\>

#### Defined in

node_modules/openai/resources/beta/assistants/files.d.ts:24

___

### list

▸ **list**(`assistantId`, `query?`, `options?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`AssistantFilesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage), [`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>

Returns a list of assistant files.

#### Parameters

| Name | Type |
| :------ | :------ |
| `assistantId` | `string` |
| `query?` | [`FileListParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.FileListParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`AssistantFilesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage), [`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>

#### Defined in

node_modules/openai/resources/beta/assistants/files.d.ts:19

▸ **list**(`assistantId`, `options?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`AssistantFilesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage), [`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assistantId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`AssistantFilesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage), [`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>

#### Defined in

node_modules/openai/resources/beta/assistants/files.d.ts:20

___

### retrieve

▸ **retrieve**(`assistantId`, `fileId`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>

Retrieves an AssistantFile.

#### Parameters

| Name | Type |
| :------ | :------ |
| `assistantId` | `string` |
| `fileId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>

#### Defined in

node_modules/openai/resources/beta/assistants/files.d.ts:15
