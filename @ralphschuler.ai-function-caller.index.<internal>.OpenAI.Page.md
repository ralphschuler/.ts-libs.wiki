# Class: Page\<Item\>

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).Page

Note: no pagination actually occurs yet, this is for forwards-compatibility.

## Type parameters

| Name |
| :------ |
| `Item` |

## Hierarchy

- [`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\>

  ↳ **`Page`**

  ↳↳ [`FileObjectsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage)

  ↳↳ [`ModelsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage)

  ↳↳ [`FineTunesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage)

## Implements

- [`PageResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.PageResponse)\<`Item`\>

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page##private)
- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#body)
- [data](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#data)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#object)
- [options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#options)
- [response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#response)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#%5Basynciterator%5D)
- [getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#getnextpage)
- [getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#getpaginateditems)
- [hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#hasnextpage)
- [iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#iterpages)
- [nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#nextpageinfo)
- [nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#nextpageparams)

## Constructors

### constructor

• **new Page**\<`Item`\>(`client`, `response`, `body`, `options`): [`Page`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page)\<`Item`\>

#### Type parameters

| Name |
| :------ |
| `Item` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient) |
| `response` | [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response) |
| `body` | [`PageResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.PageResponse)\<`Item`\> |
| `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions) |

#### Returns

[`Page`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page)\<`Item`\>

#### Overrides

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#constructor)

#### Defined in

node_modules/openai/pagination.d.ts:12

## Properties

### #private

• `Private` **#private**: `any`

#### Inherited from

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage##private)

#### Defined in

node_modules/openai/core.d.ts:135

___

### body

• `Protected` **body**: `unknown`

#### Inherited from

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#body)

#### Defined in

node_modules/openai/core.d.ts:138

___

### data

• **data**: `Item`[]

#### Implementation of

[PageResponse](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.PageResponse).[data](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.PageResponse#data)

#### Defined in

node_modules/openai/pagination.d.ts:10

___

### object

• **object**: ``"list"``

#### Implementation of

[PageResponse](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.PageResponse).[object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.PageResponse#object)

#### Defined in

node_modules/openai/pagination.d.ts:11

___

### options

• `Protected` **options**: [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\>

#### Inherited from

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#options)

#### Defined in

node_modules/openai/core.d.ts:136

___

### response

• `Protected` **response**: [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Inherited from

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#response)

#### Defined in

node_modules/openai/core.d.ts:137

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`Item`\>, `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`Item`\>, `void`, `unknown`\>

#### Inherited from

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#%5Basynciterator%5D)

#### Defined in

node_modules/openai/core.d.ts:149

___

### getNextPage

▸ **getNextPage**(): `Promise`\<[`Page`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page)\<`Item`\>\>

#### Returns

`Promise`\<[`Page`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page)\<`Item`\>\>

#### Inherited from

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#getnextpage)

#### Defined in

node_modules/openai/core.d.ts:147

___

### getPaginatedItems

▸ **getPaginatedItems**(): `Item`[]

#### Returns

`Item`[]

#### Overrides

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#getpaginateditems)

#### Defined in

node_modules/openai/pagination.d.ts:13

___

### hasNextPage

▸ **hasNextPage**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#hasnextpage)

#### Defined in

node_modules/openai/core.d.ts:146

___

### iterPages

▸ **iterPages**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\>, `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\>, `void`, `unknown`\>

#### Inherited from

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#iterpages)

#### Defined in

node_modules/openai/core.d.ts:148

___

### nextPageInfo

▸ **nextPageInfo**(): ``null``

#### Returns

``null``

#### Overrides

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#nextpageinfo)

#### Defined in

node_modules/openai/pagination.d.ts:19

___

### nextPageParams

▸ **nextPageParams**(): ``null``

This page represents a response that isn't actually paginated at the API level
so there will never be any next page params.

#### Returns

``null``

#### Overrides

[AbstractPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage).[nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#nextpageparams)

#### Defined in

node_modules/openai/pagination.d.ts:18
