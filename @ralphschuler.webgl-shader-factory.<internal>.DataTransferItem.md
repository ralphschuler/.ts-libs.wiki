# Interface: DataTransferItem

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).DataTransferItem

One drag data item. During a drag operation, each drag event has a dataTransfer property which contains a list of drag data items. Each item in the list is a DataTransferItem object.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItem)

## Table of contents

### Properties

- [kind](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransferItem#kind)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransferItem#type)

### Methods

- [getAsFile](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransferItem#getasfile)
- [getAsString](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransferItem#getasstring)
- [webkitGetAsEntry](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransferItem#webkitgetasentry)

## Properties

### kind

• `Readonly` **kind**: `string`

Returns the drag data item kind, one of: "string", "file".

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItem/kind)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6553

___

### type

• `Readonly` **type**: `string`

Returns the drag data item type string.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItem/type)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6559

## Methods

### getAsFile

▸ **getAsFile**(): ``null`` \| [`File`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#file)

Returns a File object, if the drag data item kind is File.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItem/getAsFile)

#### Returns

``null`` \| [`File`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#file)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6565

___

### getAsString

▸ **getAsString**(`callback`): `void`

Invokes the callback with the string data as the argument, if the drag data item kind is text.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItem/getAsString)

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | ``null`` \| [`FunctionStringCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FunctionStringCallback) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6571

___

### webkitGetAsEntry

▸ **webkitGetAsEntry**(): ``null`` \| [`FileSystemEntry`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystementry)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItem/webkitGetAsEntry)

#### Returns

``null`` \| [`FileSystemEntry`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filesystementry)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6573
