# Interface: FileSystemFileHandle

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).FileSystemFileHandle

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemFileHandle)

## Hierarchy

- [`FileSystemHandle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemhandle)

  ↳ **`FileSystemFileHandle`**

## Table of contents

### Properties

- [kind](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemFileHandle#kind)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemFileHandle#name)

### Methods

- [createWritable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemFileHandle#createwritable)
- [getFile](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemFileHandle#getfile)
- [isSameEntry](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemFileHandle#issameentry)

## Properties

### kind

• `Readonly` **kind**: ``"file"``

#### Overrides

FileSystemHandle.kind

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8453

___

### name

• `Readonly` **name**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemHandle/name)

#### Inherited from

FileSystemHandle.name

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8474

## Methods

### createWritable

▸ **createWritable**(`options?`): `Promise`\<[`FileSystemWritableFileStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemwritablefilestream)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemFileHandle/createWritable)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`FileSystemCreateWritableOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemCreateWritableOptions) |

#### Returns

`Promise`\<[`FileSystemWritableFileStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemwritablefilestream)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8455

___

### getFile

▸ **getFile**(): `Promise`\<[`File`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#file)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemFileHandle/getFile)

#### Returns

`Promise`\<[`File`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#file)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8457

___

### isSameEntry

▸ **isSameEntry**(`other`): `Promise`\<`boolean`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemHandle/isSameEntry)

#### Parameters

| Name | Type |
| :------ | :------ |
| `other` | [`FileSystemHandle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemhandle) |

#### Returns

`Promise`\<`boolean`\>

#### Inherited from

FileSystemHandle.isSameEntry

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8476
