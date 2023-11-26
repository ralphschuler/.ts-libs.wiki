# Class: Blob

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).Blob

The **Blob** object represents a blob, which is a file-like object of immutable, raw data;
they can be read as text or binary data, or converted into a ReadableStream
so its methods can be used for processing the data.

## Hierarchy

- **`Blob`**

  ↳ [`File`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#constructor-2)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob##private)

### Accessors

- [[toStringTag]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#%5Btostringtag%5D)
- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#size-2)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#type-2)

### Methods

- [arrayBuffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#arraybuffer-1)
- [slice](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#slice-2)
- [stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#stream-1)
- [text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#text-2)
- [[hasInstance]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#%5Bhasinstance%5D)

## Constructors

### constructor

• **new Blob**(`blobParts?`, `options?`): [`Blob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob)

Returns a new [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob) object.
The content of the blob consists of the concatenation of the values given in the parameter array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `blobParts?` | [`BlobParts`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#blobparts) | An `Array` strings, or [`ArrayBuffer`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer), [`ArrayBufferView`](https://developer.mozilla.org/en-US/docs/Web/API/ArrayBufferView), [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob) objects, or a mix of any of such objects, that will be put inside the [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob). |
| `options?` | [`BlobPropertyBag`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobPropertyBag) | An optional object of type `BlobPropertyBag`. |

#### Returns

[`Blob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob)

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:36

## Properties

### #private

• `Private` **#private**: `any`

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:27

## Accessors

### [toStringTag]

• `get` **[toStringTag]**(): `string`

#### Returns

`string`

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:65

___

### size

• `get` **size**(): `number`

Returns the size of the [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob) or [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File) in bytes.

#### Returns

`number`

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:44

___

### type

• `get` **type**(): `string`

Returns the [`MIME type`](https://developer.mozilla.org/en-US/docs/Glossary/MIME_type) of the [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob) or [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File).

#### Returns

`string`

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:40

## Methods

### arrayBuffer

▸ **arrayBuffer**(): `Promise`\<`ArrayBuffer`\>

Returns a [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that resolves with the contents of the blob as binary data contained in an [`ArrayBuffer`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer).

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:60

___

### slice

▸ **slice**(`start?`, `end?`, `contentType?`): [`Blob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob)

Creates and returns a new [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob) object which contains data from a subset of the blob on which it's called.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start?` | `number` | An index into the Blob indicating the first byte to include in the new Blob. If you specify a negative value, it's treated as an offset from the end of the Blob toward the beginning. For example, -10 would be the 10th from last byte in the Blob. The default value is 0. If you specify a value for start that is larger than the size of the source Blob, the returned Blob has size 0 and contains no data. |
| `end?` | `number` | An index into the Blob indicating the first byte that will *not* be included in the new Blob (i.e. the byte exactly at this index is not included). If you specify a negative value, it's treated as an offset from the end of the Blob toward the beginning. For example, -10 would be the 10th from last byte in the Blob. The default value is size. |
| `contentType?` | `string` | The content type to assign to the new Blob; this will be the value of its type property. The default value is an empty string. |

#### Returns

[`Blob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob)

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:52

___

### stream

▸ **stream**(): [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)\<`Uint8Array`\>

Returns a [`ReadableStream`](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream) which upon reading returns the data contained within the [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob).

#### Returns

[`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)\<`Uint8Array`\>

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:64

___

### text

▸ **text**(): `Promise`\<`string`\>

Returns a [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that resolves with a string containing the contents of the blob, interpreted as UTF-8.

#### Returns

`Promise`\<`string`\>

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:56

___

### [hasInstance]

▸ **[hasInstance]**(`value`): value is Blob

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `unknown` |

#### Returns

value is Blob

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:28
