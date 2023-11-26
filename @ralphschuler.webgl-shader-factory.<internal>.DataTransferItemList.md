# Interface: DataTransferItemList

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).DataTransferItemList

A list of DataTransferItem objects representing items being dragged. During a drag operation, each DragEvent has a dataTransfer property and that property is a DataTransferItemList.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItemList)

## Indexable

▪ [index: `number`]: [`DataTransferItem`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#datatransferitem)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransferItemList#length)

### Methods

- [add](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransferItemList#add)
- [clear](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransferItemList#clear)
- [remove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransferItemList#remove)

## Properties

### length

• `Readonly` **length**: `number`

Returns the number of items in the drag data store.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItemList/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6592

## Methods

### add

▸ **add**(`data`, `type`): ``null`` \| [`DataTransferItem`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#datatransferitem)

Adds a new entry for the given data to the drag data store. If the data is plain text then a type string has to be provided also.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItemList/add)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |
| `type` | `string` |

#### Returns

``null`` \| [`DataTransferItem`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#datatransferitem)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6598

▸ **add**(`data`): ``null`` \| [`DataTransferItem`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#datatransferitem)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`File`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#file) |

#### Returns

``null`` \| [`DataTransferItem`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#datatransferitem)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6599

___

### clear

▸ **clear**(): `void`

Removes all the entries in the drag data store.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItemList/clear)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6605

___

### remove

▸ **remove**(`index`): `void`

Removes the indexth entry in the drag data store.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransferItemList/remove)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6611
