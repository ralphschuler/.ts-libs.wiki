# Class: AssistantFilesPage

[Assistants](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants).[Files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files).AssistantFilesPage

## Hierarchy

- [`CursorPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>

  ↳ **`AssistantFilesPage`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage##private)
- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#body)
- [data](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#data)
- [options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#options)
- [response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#response)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#%5Basynciterator%5D)
- [getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#getnextpage)
- [getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#getpaginateditems)
- [hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#hasnextpage)
- [iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#iterpages)
- [nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#nextpageinfo)
- [nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage#nextpageparams)

## Constructors

### constructor

• **new AssistantFilesPage**(`client`, `response`, `body`, `options`): [`AssistantFilesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient) |
| `response` | [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response) |
| `body` | [`CursorPageResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPageResponse)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\> |
| `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions) |

#### Returns

[`AssistantFilesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage)

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#constructor)

#### Defined in

node_modules/openai/pagination.d.ts:38

## Properties

### #private

• `Private` **#private**: `any`

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage##private)

#### Defined in

node_modules/openai/core.d.ts:135

___

### body

• `Protected` **body**: `unknown`

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#body)

#### Defined in

node_modules/openai/core.d.ts:138

___

### data

• **data**: [`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)[]

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[data](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#data)

#### Defined in

node_modules/openai/pagination.d.ts:37

___

### options

• `Protected` **options**: [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\>

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#options)

#### Defined in

node_modules/openai/core.d.ts:136

___

### response

• `Protected` **response**: [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#response)

#### Defined in

node_modules/openai/core.d.ts:137

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile), `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile), `void`, `unknown`\>

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#%5Basynciterator%5D)

#### Defined in

node_modules/openai/core.d.ts:149

___

### getNextPage

▸ **getNextPage**(): `Promise`\<[`AssistantFilesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage)\>

#### Returns

`Promise`\<[`AssistantFilesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFilesPage)\>

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#getnextpage)

#### Defined in

node_modules/openai/core.d.ts:147

___

### getPaginatedItems

▸ **getPaginatedItems**(): [`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)[]

#### Returns

[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)[]

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#getpaginateditems)

#### Defined in

node_modules/openai/pagination.d.ts:39

___

### hasNextPage

▸ **hasNextPage**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#hasnextpage)

#### Defined in

node_modules/openai/core.d.ts:146

___

### iterPages

▸ **iterPages**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>, `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`AssistantFile`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Files.AssistantFile)\>, `void`, `unknown`\>

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#iterpages)

#### Defined in

node_modules/openai/core.d.ts:148

___

### nextPageInfo

▸ **nextPageInfo**(): ``null`` \| [`PageInfo`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#pageinfo)

#### Returns

``null`` \| [`PageInfo`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#pageinfo)

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#nextpageinfo)

#### Defined in

node_modules/openai/pagination.d.ts:41

___

### nextPageParams

▸ **nextPageParams**(): ``null`` \| [`Partial`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#partial)\<[`CursorPageParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPageParams)\>

#### Returns

``null`` \| [`Partial`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#partial)\<[`CursorPageParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPageParams)\>

**`Deprecated`**

Use nextPageInfo instead

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#nextpageparams)

#### Defined in

node_modules/openai/pagination.d.ts:40
