# Interface: FileLike

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).FileLike

## Implemented by

- [`File`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.File)

## Table of contents

### Properties

- [[toStringTag]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#%5Btostringtag%5D)
- [lastModified](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#lastmodified-1)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#name-1)
- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#size-1)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#type-1)

### Methods

- [stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FileLike#stream)

## Properties

### [toStringTag]

• **[toStringTag]**: `string`

#### Defined in

node_modules/formdata-node/@type/File.d.ts:19

___

### lastModified

• `Readonly` **lastModified**: `number`

The last modified date of the file as the number of milliseconds since the Unix epoch (January 1, 1970 at midnight). Files without a known last modified date return the current date.

#### Defined in

node_modules/formdata-node/@type/File.d.ts:18

___

### name

• `Readonly` **name**: `string`

Name of the file referenced by the File object.

#### Defined in

node_modules/formdata-node/@type/File.d.ts:6

___

### size

• `Readonly` **size**: `number`

Size of the file parts in bytes

#### Defined in

node_modules/formdata-node/@type/File.d.ts:10

___

### type

• `Readonly` **type**: `string`

Returns the media type ([`MIME`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)) of the file represented by a `File` object.

#### Defined in

node_modules/formdata-node/@type/File.d.ts:14

## Methods

### stream

▸ **stream**(): [`AsyncIterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable)\<`Uint8Array`\>

Returns a [`ReadableStream`](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream) which upon reading returns the data contained within the [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File).

#### Returns

[`AsyncIterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable)\<`Uint8Array`\>

#### Defined in

node_modules/formdata-node/@type/File.d.ts:23
