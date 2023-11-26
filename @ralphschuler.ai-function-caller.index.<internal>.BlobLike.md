# Interface: BlobLike

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).BlobLike

Intended to match web.Blob, node.Blob, node-fetch.Blob, etc.

## Hierarchy

- **`BlobLike`**

  ↳ [`FileLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike)

## Table of contents

### Properties

- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobLike#size)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobLike#type)

### Methods

- [slice](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobLike#slice)
- [text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobLike#text)

## Properties

### size

• `Readonly` **size**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/size)

#### Defined in

node_modules/openai/uploads.d.ts:22

___

### type

• `Readonly` **type**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/type)

#### Defined in

node_modules/openai/uploads.d.ts:24

## Methods

### slice

▸ **slice**(`start?`, `end?`): [`BlobLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobLike)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/slice)

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | `number` |
| `end?` | `number` |

#### Returns

[`BlobLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobLike)

#### Defined in

node_modules/openai/uploads.d.ts:28

___

### text

▸ **text**(): `Promise`\<`string`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/text)

#### Returns

`Promise`\<`string`\>

#### Defined in

node_modules/openai/uploads.d.ts:26
