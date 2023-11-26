# Class: Files

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).Files

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Files`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files#_client)

### Methods

- [content](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files#content)
- [create](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files#create)
- [del](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files#del)
- [list](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files#list)
- [retrieve](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files#retrieve)
- [retrieveContent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files#retrievecontent)
- [waitForProcessing](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files#waitforprocessing)

## Constructors

### constructor

• **new Files**(`client`): [`Files`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Files`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files)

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

### content

▸ **content**(`fileId`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)\>

Returns the contents of the specified file.

#### Parameters

| Name | Type |
| :------ | :------ |
| `fileId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)\>

#### Defined in

node_modules/openai/resources/files.d.ts:37

___

### create

▸ **create**(`body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

Upload a file that can be used across various endpoints/features. The size of
all the files uploaded by one organization can be up to 100 GB.

The size of individual files for can be a maximum of 512MB. See the
[Assistants Tools guide](https://platform.openai.com/docs/assistants/tools) to
learn more about the types of files supported. The Fine-tuning API only supports
`.jsonl` files.

Please [contact us](https://help.openai.com/) if you need to increase these
storage limits.

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`FileCreateParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileCreateParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

#### Defined in

node_modules/openai/resources/files.d.ts:20

___

### del

▸ **del**(`fileId`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FileDeleted`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileDeleted)\>

Delete a file.

#### Parameters

| Name | Type |
| :------ | :------ |
| `fileId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FileDeleted`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileDeleted)\>

#### Defined in

node_modules/openai/resources/files.d.ts:33

___

### list

▸ **list**(`query?`, `options?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FileObjectsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage), [`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

Returns a list of files that belong to the user's organization.

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | [`FileListParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileListParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FileObjectsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage), [`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

#### Defined in

node_modules/openai/resources/files.d.ts:28

▸ **list**(`options?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FileObjectsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage), [`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FileObjectsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage), [`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

#### Defined in

node_modules/openai/resources/files.d.ts:29

___

### retrieve

▸ **retrieve**(`fileId`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

Returns information about a specific file.

#### Parameters

| Name | Type |
| :------ | :------ |
| `fileId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

#### Defined in

node_modules/openai/resources/files.d.ts:24

___

### retrieveContent

▸ **retrieveContent**(`fileId`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`string`\>

Returns the contents of the specified file.

#### Parameters

| Name | Type |
| :------ | :------ |
| `fileId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`string`\>

**`Deprecated`**

The `.content()` method should be used instead

#### Defined in

node_modules/openai/resources/files.d.ts:43

___

### waitForProcessing

▸ **waitForProcessing**(`id`, `«destructured»?`): `Promise`\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

Waits for the given file to be processed, default timeout is 30 mins.

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `«destructured»` | `Object` |
| › `maxWait?` | `number` |
| › `pollInterval?` | `number` |

#### Returns

`Promise`\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

#### Defined in

node_modules/openai/resources/files.d.ts:47
