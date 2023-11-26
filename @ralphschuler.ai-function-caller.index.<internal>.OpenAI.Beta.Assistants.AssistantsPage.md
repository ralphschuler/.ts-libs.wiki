# Class: AssistantsPage

[Beta](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta).[Assistants](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants).AssistantsPage

## Hierarchy

- [`CursorPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage)\<[`Assistant`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant)\>

  ↳ **`AssistantsPage`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage##private)
- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#body)
- [data](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#data)
- [options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#options)
- [response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#response)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#%5Basynciterator%5D)
- [getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#getnextpage)
- [getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#getpaginateditems)
- [hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#hasnextpage)
- [iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#iterpages)
- [nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#nextpageinfo)
- [nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage#nextpageparams)

## Constructors

### constructor

• **new AssistantsPage**(`client`, `response`, `body`, `options`): [`AssistantsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient) |
| `response` | [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response) |
| `body` | [`CursorPageResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPageResponse)\<[`Assistant`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant)\> |
| `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions) |

#### Returns

[`AssistantsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage)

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

• **data**: [`Assistant`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant)[]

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

▸ **[asyncIterator]**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Assistant`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant), `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Assistant`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant), `void`, `unknown`\>

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#%5Basynciterator%5D)

#### Defined in

node_modules/openai/core.d.ts:149

___

### getNextPage

▸ **getNextPage**(): `Promise`\<[`AssistantsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage)\>

#### Returns

`Promise`\<[`AssistantsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.AssistantsPage)\>

#### Inherited from

[CursorPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage).[getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage#getnextpage)

#### Defined in

node_modules/openai/core.d.ts:147

___

### getPaginatedItems

▸ **getPaginatedItems**(): [`Assistant`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant)[]

#### Returns

[`Assistant`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant)[]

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

▸ **iterPages**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`Assistant`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant)\>, `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`Assistant`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Assistants.Assistant)\>, `void`, `unknown`\>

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
