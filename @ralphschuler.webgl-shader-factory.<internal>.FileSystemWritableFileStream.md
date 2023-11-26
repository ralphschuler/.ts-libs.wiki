# Interface: FileSystemWritableFileStream

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).FileSystemWritableFileStream

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemWritableFileStream)

## Hierarchy

- [`WritableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#writablestream)

  ↳ **`FileSystemWritableFileStream`**

## Table of contents

### Properties

- [locked](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemWritableFileStream#locked)

### Methods

- [abort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemWritableFileStream#abort)
- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemWritableFileStream#close)
- [getWriter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemWritableFileStream#getwriter)
- [seek](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemWritableFileStream#seek)
- [truncate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemWritableFileStream#truncate)
- [write](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemWritableFileStream#write)

## Properties

### locked

• `Readonly` **locked**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStream/locked)

#### Inherited from

WritableStream.locked

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26026

## Methods

### abort

▸ **abort**(`reason?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStream/abort)

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `any` |

#### Returns

`Promise`\<`void`\>

#### Inherited from

WritableStream.abort

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26028

___

### close

▸ **close**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStream/close)

#### Returns

`Promise`\<`void`\>

#### Inherited from

WritableStream.close

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26030

___

### getWriter

▸ **getWriter**(): [`WritableStreamDefaultWriter`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#writablestreamdefaultwriter)\<`any`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStream/getWriter)

#### Returns

[`WritableStreamDefaultWriter`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#writablestreamdefaultwriter)\<`any`\>

#### Inherited from

WritableStream.getWriter

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26032

___

### seek

▸ **seek**(`position`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemWritableFileStream/seek)

#### Parameters

| Name | Type |
| :------ | :------ |
| `position` | `number` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8491

___

### truncate

▸ **truncate**(`size`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemWritableFileStream/truncate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `size` | `number` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8493

___

### write

▸ **write**(`data`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemWritableFileStream/write)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`FileSystemWriteChunkType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemwritechunktype) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8495
