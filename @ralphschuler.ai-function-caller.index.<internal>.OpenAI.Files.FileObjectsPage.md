# Class: FileObjectsPage

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files).FileObjectsPage

Note: no pagination actually occurs yet, this is for forwards-compatibility.

## Hierarchy

- [`Page`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>

  ↳ **`FileObjectsPage`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage##private)
- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#body)
- [data](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#data)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#object)
- [options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#options)
- [response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#response)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#%5Basynciterator%5D)
- [getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#getnextpage)
- [getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#getpaginateditems)
- [hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#hasnextpage)
- [iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#iterpages)
- [nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#nextpageinfo)
- [nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage#nextpageparams)

## Constructors

### constructor

• **new FileObjectsPage**(`client`, `response`, `body`, `options`): [`FileObjectsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient) |
| `response` | [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response) |
| `body` | [`PageResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.PageResponse)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\> |
| `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions) |

#### Returns

[`FileObjectsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage)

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

• **data**: [`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)[]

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

▸ **[asyncIterator]**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject), `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject), `void`, `unknown`\>

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#%5Basynciterator%5D)

#### Defined in

node_modules/openai/core.d.ts:149

___

### getNextPage

▸ **getNextPage**(): `Promise`\<[`FileObjectsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage)\>

#### Returns

`Promise`\<[`FileObjectsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObjectsPage)\>

#### Inherited from

[Page](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page).[getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page#getnextpage)

#### Defined in

node_modules/openai/core.d.ts:147

___

### getPaginatedItems

▸ **getPaginatedItems**(): [`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)[]

#### Returns

[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)[]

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

▸ **iterPages**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>, `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<[`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)\>, `void`, `unknown`\>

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
