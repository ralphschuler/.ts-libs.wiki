# Class: ModelsPage

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Models](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models).ModelsPage

Note: no pagination actually occurs yet, this is for forwards-compatibility.

## Hierarchy

- [`Page`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page)\<[`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)\>

  ↳ **`ModelsPage`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage##private)
- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#body)
- [data](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#data)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#object)
- [options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#options)
- [response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#response)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#%5Basynciterator%5D)
- [getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#getnextpage)
- [getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#getpaginateditems)
- [hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#hasnextpage)
- [iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#iterpages)
- [nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#nextpageinfo)
- [nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage#nextpageparams)

## Constructors

### constructor

• **new ModelsPage**(`client`, `response`, `body`, `options`): [`ModelsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient) |
| `response` | [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response) |
| `body` | [`PageResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.PageResponse)\<[`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)\> |
| `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions) |

#### Returns

[`ModelsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage)

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#constructor)

#### Defined in

node_modules/openai/pagination.d.ts:12

## Properties

### #private

• `Private` **#private**: `any`

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page##private)

#### Defined in

node_modules/openai/core.d.ts:135

___

### body

• `Protected` **body**: `unknown`

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#body)

#### Defined in

node_modules/openai/core.d.ts:138

___

### data

• **data**: [`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)[]

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[data](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#data)

#### Defined in

node_modules/openai/pagination.d.ts:10

___

### object

• **object**: ``"list"``

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#object)

#### Defined in

node_modules/openai/pagination.d.ts:11

___

### options

• `Protected` **options**: [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\>

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#options)

#### Defined in

node_modules/openai/core.d.ts:136

___

### response

• `Protected` **response**: [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#response)

#### Defined in

node_modules/openai/core.d.ts:137

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model), `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model), `void`, `unknown`\>

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#%5Basynciterator%5D)

#### Defined in

node_modules/openai/core.d.ts:149

___

### getNextPage

▸ **getNextPage**(): `Promise`\<[`ModelsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage)\>

#### Returns

`Promise`\<[`ModelsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage)\>

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#getnextpage)

#### Defined in

node_modules/openai/core.d.ts:147

___

### getPaginatedItems

▸ **getPaginatedItems**(): [`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)[]

#### Returns

[`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)[]

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#getpaginateditems)

#### Defined in

node_modules/openai/pagination.d.ts:13

___

### hasNextPage

▸ **hasNextPage**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#hasnextpage)

#### Defined in

node_modules/openai/core.d.ts:146

___

### iterPages

▸ **iterPages**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)\>, `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)\>, `void`, `unknown`\>

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#iterpages)

#### Defined in

node_modules/openai/core.d.ts:148

___

### nextPageInfo

▸ **nextPageInfo**(): ``null``

#### Returns

``null``

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#nextpageinfo)

#### Defined in

node_modules/openai/pagination.d.ts:19

___

### nextPageParams

▸ **nextPageParams**(): ``null``

This page represents a response that isn't actually paginated at the API level
so there will never be any next page params.

#### Returns

``null``

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#nextpageparams)

#### Defined in

node_modules/openai/pagination.d.ts:18
