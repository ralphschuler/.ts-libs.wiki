# Class: AbstractPage\<Item\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AbstractPage

## Type parameters

| Name |
| :------ |
| `Item` |

## Hierarchy

- **`AbstractPage`**

  ↳ [`Page`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Page)

  ↳ [`CursorPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPage)

## Implements

- [`AsyncIterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable)\<`Item`\>

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage##private)
- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#body)
- [options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#options)
- [response](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#response)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#%5Basynciterator%5D)
- [getNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#getnextpage)
- [getPaginatedItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#getpaginateditems)
- [hasNextPage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#hasnextpage)
- [iterPages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#iterpages)
- [nextPageInfo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#nextpageinfo)
- [nextPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage#nextpageparams)

## Constructors

### constructor

• **new AbstractPage**\<`Item`\>(`client`, `response`, `body`, `options`): [`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\>

#### Type parameters

| Name |
| :------ |
| `Item` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient) |
| `response` | [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response) |
| `body` | `unknown` |
| `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\>

#### Defined in

node_modules/openai/core.d.ts:139

## Properties

### #private

• `Private` **#private**: `any`

#### Defined in

node_modules/openai/core.d.ts:135

___

### body

• `Protected` **body**: `unknown`

#### Defined in

node_modules/openai/core.d.ts:138

___

### options

• `Protected` **options**: [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\>

#### Defined in

node_modules/openai/core.d.ts:136

___

### response

• `Protected` **response**: [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Defined in

node_modules/openai/core.d.ts:137

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`Item`\>, `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`Item`\>, `void`, `unknown`\>

#### Implementation of

[AsyncIterable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable#%5Basynciterator%5D)

#### Defined in

node_modules/openai/core.d.ts:149

___

### getNextPage

▸ **getNextPage**(): `Promise`\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\>\>

#### Returns

`Promise`\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\>\>

#### Defined in

node_modules/openai/core.d.ts:147

___

### getPaginatedItems

▸ **getPaginatedItems**(): `Item`[]

#### Returns

`Item`[]

#### Defined in

node_modules/openai/core.d.ts:145

___

### hasNextPage

▸ **hasNextPage**(): `boolean`

#### Returns

`boolean`

#### Defined in

node_modules/openai/core.d.ts:146

___

### iterPages

▸ **iterPages**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\>, `void`, `unknown`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\>, `void`, `unknown`\>

#### Defined in

node_modules/openai/core.d.ts:148

___

### nextPageInfo

▸ **nextPageInfo**(): ``null`` \| [`PageInfo`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#pageinfo)

#### Returns

``null`` \| [`PageInfo`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#pageinfo)

#### Defined in

node_modules/openai/core.d.ts:144

___

### nextPageParams

▸ **nextPageParams**(): ``null`` \| [`Partial`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\>

#### Returns

``null`` \| [`Partial`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\>

**`Deprecated`**

Use nextPageInfo instead

#### Defined in

node_modules/openai/core.d.ts:143
