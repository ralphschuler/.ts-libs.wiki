# Interface: File

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).File

Provides information about files and allows JavaScript in a web page to access their content.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/File)

## Hierarchy

- `Blob`

  ↳ **`File`**

## Table of contents

### Properties

- [lastModified](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.File#lastmodified)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.File#name)
- [size](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.File#size)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.File#type)
- [webkitRelativePath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.File#webkitrelativepath)

### Methods

- [arrayBuffer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.File#arraybuffer)
- [slice](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.File#slice)
- [stream](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.File#stream)
- [text](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.File#text)

## Properties

### lastModified

• `Readonly` **lastModified**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/File/lastModified)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8264

___

### name

• `Readonly` **name**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/File/name)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8266

___

### size

• `Readonly` **size**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/size)

#### Inherited from

Blob.size

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3112

___

### type

• `Readonly` **type**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/type)

#### Inherited from

Blob.type

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3114

___

### webkitRelativePath

• `Readonly` **webkitRelativePath**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/File/webkitRelativePath)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8268

## Methods

### arrayBuffer

▸ **arrayBuffer**(): `Promise`\<`ArrayBuffer`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/arrayBuffer)

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Inherited from

Blob.arrayBuffer

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3116

___

### slice

▸ **slice**(`start?`, `end?`, `contentType?`): `Blob`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/slice)

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | `number` |
| `end?` | `number` |
| `contentType?` | `string` |

#### Returns

`Blob`

#### Inherited from

Blob.slice

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3118

___

### stream

▸ **stream**(): [`ReadableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestream)\<`Uint8Array`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/stream)

#### Returns

[`ReadableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestream)\<`Uint8Array`\>

#### Inherited from

Blob.stream

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3120

___

### text

▸ **text**(): `Promise`\<`string`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Blob/text)

#### Returns

`Promise`\<`string`\>

#### Inherited from

Blob.text

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3122
