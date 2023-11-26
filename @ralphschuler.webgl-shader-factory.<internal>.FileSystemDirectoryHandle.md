# Interface: FileSystemDirectoryHandle

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).FileSystemDirectoryHandle

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemDirectoryHandle)

## Hierarchy

- [`FileSystemHandle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemhandle)

  ↳ **`FileSystemDirectoryHandle`**

## Table of contents

### Properties

- [kind](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryHandle#kind)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryHandle#name)

### Methods

- [getDirectoryHandle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryHandle#getdirectoryhandle)
- [getFileHandle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryHandle#getfilehandle)
- [isSameEntry](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryHandle#issameentry)
- [removeEntry](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryHandle#removeentry)
- [resolve](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryHandle#resolve)

## Properties

### kind

• `Readonly` **kind**: ``"directory"``

#### Overrides

FileSystemHandle.kind

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8388

___

### name

• `Readonly` **name**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemHandle/name)

#### Inherited from

FileSystemHandle.name

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8474

## Methods

### getDirectoryHandle

▸ **getDirectoryHandle**(`name`, `options?`): `Promise`\<[`FileSystemDirectoryHandle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemdirectoryhandle)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemDirectoryHandle/getDirectoryHandle)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `options?` | [`FileSystemGetDirectoryOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemGetDirectoryOptions) |

#### Returns

`Promise`\<[`FileSystemDirectoryHandle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemdirectoryhandle)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8390

___

### getFileHandle

▸ **getFileHandle**(`name`, `options?`): `Promise`\<[`FileSystemFileHandle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemfilehandle)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemDirectoryHandle/getFileHandle)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `options?` | [`FileSystemGetFileOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemGetFileOptions) |

#### Returns

`Promise`\<[`FileSystemFileHandle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemfilehandle)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8392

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

___

### removeEntry

▸ **removeEntry**(`name`, `options?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemDirectoryHandle/removeEntry)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `options?` | [`FileSystemRemoveOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemRemoveOptions) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8394

___

### resolve

▸ **resolve**(`possibleDescendant`): `Promise`\<``null`` \| `string`[]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemDirectoryHandle/resolve)

#### Parameters

| Name | Type |
| :------ | :------ |
| `possibleDescendant` | [`FileSystemHandle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemhandle) |

#### Returns

`Promise`\<``null`` \| `string`[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8396
