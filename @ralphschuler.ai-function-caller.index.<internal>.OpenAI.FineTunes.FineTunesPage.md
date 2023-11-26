# Class: FineTunesPage

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[FineTunes](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes).FineTunesPage

Note: no pagination actually occurs yet, this is for forwards-compatibility.

## Hierarchy

- [`Page`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page)\<[`FineTune`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune)\>

  ↳ **`FineTunesPage`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage##private)
- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#body)
- [data](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#data)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#object)
- [options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#options)
- [response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#response)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#%5Basynciterator%5D)
- [getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#getnextpage)
- [getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#getpaginateditems)
- [hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#hasnextpage)
- [iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#iterpages)
- [nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#nextpageinfo)
- [nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage#nextpageparams)

## Constructors

### constructor

• **new FineTunesPage**(`client`, `response`, `body`, `options`): [`FineTunesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient) |
| `response` | [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response) |
| `body` | [`PageResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.PageResponse)\<[`FineTune`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune)\> |
| `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions) |

#### Returns

[`FineTunesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage)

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

• **data**: [`FineTune`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune)[]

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

▸ **[asyncIterator]**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`FineTune`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune), `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`FineTune`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune), `void`, `unknown`\>

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#%5Basynciterator%5D)

#### Defined in

node_modules/openai/core.d.ts:149

___

### getNextPage

▸ **getNextPage**(): `Promise`\<[`FineTunesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage)\>

#### Returns

`Promise`\<[`FineTunesPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTunesPage)\>

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#getnextpage)

#### Defined in

node_modules/openai/core.d.ts:147

___

### getPaginatedItems

▸ **getPaginatedItems**(): [`FineTune`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune)[]

#### Returns

[`FineTune`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune)[]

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

▸ **iterPages**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`FineTune`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune)\>, `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`FineTune`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune)\>, `void`, `unknown`\>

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
