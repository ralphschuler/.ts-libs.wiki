# Interface: DataTransfer

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).DataTransfer

Used to hold the data that is being dragged during a drag and drop operation. It may hold one or more data items, each of one or more data types. For more information about drag and drop, see HTML Drag and Drop API.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer)

## Table of contents

### Properties

- [dropEffect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransfer#dropeffect)
- [effectAllowed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransfer#effectallowed)
- [files](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransfer#files)
- [items](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransfer#items)
- [types](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransfer#types)

### Methods

- [clearData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransfer#cleardata)
- [getData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransfer#getdata)
- [setData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransfer#setdata)
- [setDragImage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DataTransfer#setdragimage)

## Properties

### dropEffect

• **dropEffect**: ``"link"`` \| ``"none"`` \| ``"copy"`` \| ``"move"``

Returns the kind of operation that is currently selected. If the kind of operation isn't one of those that is allowed by the effectAllowed attribute, then the operation will fail.

Can be set, to change the selected operation.

The possible values are "none", "copy", "link", and "move".

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer/dropEffect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6482

___

### effectAllowed

• **effectAllowed**: ``"link"`` \| ``"all"`` \| ``"none"`` \| ``"copy"`` \| ``"move"`` \| ``"copyLink"`` \| ``"copyMove"`` \| ``"linkMove"`` \| ``"uninitialized"``

Returns the kinds of operations that are to be allowed.

Can be set (during the dragstart event), to change the allowed operations.

The possible values are "none", "copy", "copyLink", "copyMove", "link", "linkMove", "move", "all", and "uninitialized",

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer/effectAllowed)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6492

___

### files

• `Readonly` **files**: [`FileList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#filelist)

Returns a FileList of the files being dragged, if any.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer/files)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6498

___

### items

• `Readonly` **items**: [`DataTransferItemList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#datatransferitemlist)

Returns a DataTransferItemList object, with the drag data.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer/items)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6504

___

### types

• `Readonly` **types**: readonly `string`[]

Returns a frozen array listing the formats that were set in the dragstart event. In addition, if any files are being dragged, then one of the types will be the string "Files".

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer/types)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6510

## Methods

### clearData

▸ **clearData**(`format?`): `void`

Removes the data of the specified formats. Removes all data if the argument is omitted.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer/clearData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `format?` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6516

___

### getData

▸ **getData**(`format`): `string`

Returns the specified data. If there is no such data, returns the empty string.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer/getData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `format` | `string` |

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6522

___

### setData

▸ **setData**(`format`, `data`): `void`

Adds the specified data.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer/setData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `format` | `string` |
| `data` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6528

___

### setDragImage

▸ **setDragImage**(`image`, `x`, `y`): `void`

Uses the given element to update the drag feedback, replacing any previously specified feedback.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DataTransfer/setDragImage)

#### Parameters

| Name | Type |
| :------ | :------ |
| `image` | [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6534
