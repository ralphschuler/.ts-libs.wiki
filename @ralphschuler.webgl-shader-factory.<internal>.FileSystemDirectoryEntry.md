# Interface: FileSystemDirectoryEntry

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).FileSystemDirectoryEntry

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemDirectoryEntry)

## Hierarchy

- [`FileSystemEntry`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystementry)

  ↳ **`FileSystemDirectoryEntry`**

## Table of contents

### Properties

- [filesystem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryEntry#filesystem)
- [fullPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryEntry#fullpath)
- [isDirectory](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryEntry#isdirectory)
- [isFile](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryEntry#isfile)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryEntry#name)

### Methods

- [createReader](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryEntry#createreader)
- [getDirectory](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryEntry#getdirectory)
- [getFile](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryEntry#getfile)
- [getParent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemDirectoryEntry#getparent)

## Properties

### filesystem

• `Readonly` **filesystem**: [`FileSystem`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystem)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemEntry/filesystem)

#### Inherited from

FileSystemEntry.filesystem

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8418

___

### fullPath

• `Readonly` **fullPath**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemEntry/fullPath)

#### Inherited from

FileSystemEntry.fullPath

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8420

___

### isDirectory

• `Readonly` **isDirectory**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemEntry/isDirectory)

#### Inherited from

FileSystemEntry.isDirectory

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8422

___

### isFile

• `Readonly` **isFile**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemEntry/isFile)

#### Inherited from

FileSystemEntry.isFile

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8424

___

### name

• `Readonly` **name**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemEntry/name)

#### Inherited from

FileSystemEntry.name

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8426

## Methods

### createReader

▸ **createReader**(): [`FileSystemDirectoryReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemdirectoryreader)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemDirectoryEntry/createReader)

#### Returns

[`FileSystemDirectoryReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystemdirectoryreader)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8370

___

### getDirectory

▸ **getDirectory**(`path?`, `options?`, `successCallback?`, `errorCallback?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemDirectoryEntry/getDirectory)

#### Parameters

| Name | Type |
| :------ | :------ |
| `path?` | ``null`` \| `string` |
| `options?` | [`FileSystemFlags`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemFlags) |
| `successCallback?` | [`FileSystemEntryCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemEntryCallback) |
| `errorCallback?` | [`ErrorCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ErrorCallback) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8372

___

### getFile

▸ **getFile**(`path?`, `options?`, `successCallback?`, `errorCallback?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemDirectoryEntry/getFile)

#### Parameters

| Name | Type |
| :------ | :------ |
| `path?` | ``null`` \| `string` |
| `options?` | [`FileSystemFlags`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemFlags) |
| `successCallback?` | [`FileSystemEntryCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemEntryCallback) |
| `errorCallback?` | [`ErrorCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ErrorCallback) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8374

___

### getParent

▸ **getParent**(`successCallback?`, `errorCallback?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FileSystemEntry/getParent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `successCallback?` | [`FileSystemEntryCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FileSystemEntryCallback) |
| `errorCallback?` | [`ErrorCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ErrorCallback) |

#### Returns

`void`

#### Inherited from

FileSystemEntry.getParent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8428
