# Class: File

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).File

The **File** interface provides information about files and allows JavaScript to access their content.

## Hierarchy

- [`Blob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob)

  ↳ **`File`**

## Implements

- [`FileLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File##private)
- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File##private-1)

### Accessors

- [[toStringTag]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#%5Btostringtag%5D)
- [lastModified](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#lastmodified)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#name)
- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#size)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#type)
- [webkitRelativePath](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#webkitrelativepath)

### Methods

- [arrayBuffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#arraybuffer)
- [slice](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#slice)
- [stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#stream)
- [text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#text)
- [[hasInstance]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File#%5Bhasinstance%5D)

## Constructors

### constructor

• **new File**(`fileBits`, `name`, `options?`): [`File`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File)

Creates a new File instance.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fileBits` | [`BlobParts`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#blobparts) | An `Array` strings, or [`ArrayBuffer`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer), [`ArrayBufferView`](https://developer.mozilla.org/en-US/docs/Web/API/ArrayBufferView), [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob) objects, or a mix of any of such objects, that will be put inside the [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File). |
| `name` | `string` | The name of the file. |
| `options?` | [`FilePropertyBag`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FilePropertyBag) | An options object containing optional attributes for the file. |

#### Returns

[`File`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File)

#### Overrides

[Blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#constructor-2)

#### Defined in

node_modules/formdata-node/@type/File.d.ts:48

## Properties

### #private

• `Private` **#private**: `any`

#### Inherited from

[Blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob).[#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob##private)

#### Defined in

node_modules/formdata-node/@type/File.d.ts:39

___

### #private

• `Private` **#private**: `any`

#### Inherited from

Blob.#private

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:27

## Accessors

### [toStringTag]

• `get` **[toStringTag]**(): `string`

#### Returns

`string`

#### Implementation of

[FileLike](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike).[[toStringTag]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#%5Btostringtag%5D)

#### Overrides

Blob.[toStringTag]

#### Defined in

node_modules/formdata-node/@type/File.d.ts:52

___

### lastModified

• `get` **lastModified**(): `number`

The last modified date of the file as the number of milliseconds since the Unix epoch (January 1, 1970 at midnight). Files without a known last modified date return the current date.

#### Returns

`number`

#### Implementation of

[FileLike](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike).[lastModified](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#lastmodified-1)

#### Defined in

node_modules/formdata-node/@type/File.d.ts:50

___

### name

• `get` **name**(): `string`

Name of the file referenced by the File object.

#### Returns

`string`

#### Implementation of

[FileLike](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike).[name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#name-1)

#### Defined in

node_modules/formdata-node/@type/File.d.ts:49

___

### size

• `get` **size**(): `number`

Returns the size of the [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob) or [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File) in bytes.

#### Returns

`number`

#### Implementation of

[FileLike](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike).[size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#size-1)

#### Inherited from

Blob.size

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:44

___

### type

• `get` **type**(): `string`

Returns the [`MIME type`](https://developer.mozilla.org/en-US/docs/Glossary/MIME_type) of the [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob) or [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File).

#### Returns

`string`

#### Implementation of

[FileLike](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike).[type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#type-1)

#### Inherited from

Blob.type

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:40

___

### webkitRelativePath

• `get` **webkitRelativePath**(): `string`

#### Returns

`string`

#### Defined in

node_modules/formdata-node/@type/File.d.ts:51

## Methods

### arrayBuffer

▸ **arrayBuffer**(): `Promise`\<`ArrayBuffer`\>

Returns a [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that resolves with the contents of the blob as binary data contained in an [`ArrayBuffer`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer).

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Inherited from

[Blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob).[arrayBuffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#arraybuffer-1)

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

#### Inherited from

[Blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob).[slice](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#slice-2)

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:52

___

### stream

▸ **stream**(): [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)\<`Uint8Array`\>

Returns a [`ReadableStream`](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream) which upon reading returns the data contained within the [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob).

#### Returns

[`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)\<`Uint8Array`\>

#### Implementation of

[FileLike](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike).[stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#stream)

#### Inherited from

[Blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob).[stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#stream-1)

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:64

___

### text

▸ **text**(): `Promise`\<`string`\>

Returns a [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that resolves with a string containing the contents of the blob, interpreted as UTF-8.

#### Returns

`Promise`\<`string`\>

#### Inherited from

[Blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob).[text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#text-2)

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:56

___

### [hasInstance]

▸ **[hasInstance]**(`value`): value is File

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `unknown` |

#### Returns

value is File

#### Overrides

[Blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob).[[hasInstance]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob#%5Bhasinstance%5D)

#### Defined in

node_modules/formdata-node/@type/File.d.ts:40
