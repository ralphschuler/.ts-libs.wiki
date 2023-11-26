# Interface: Selection

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Selection

A Selection object represents the range of text selected by the user or the current position of the caret. To obtain a Selection object for examination or modification, call Window.getSelection().

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection)

## Table of contents

### Properties

- [anchorNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#anchornode)
- [anchorOffset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#anchoroffset)
- [focusNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#focusnode)
- [focusOffset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#focusoffset)
- [isCollapsed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#iscollapsed)
- [rangeCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#rangecount)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#type)

### Methods

- [addRange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#addrange)
- [collapse](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#collapse)
- [collapseToEnd](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#collapsetoend)
- [collapseToStart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#collapsetostart)
- [containsNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#containsnode)
- [deleteFromDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#deletefromdocument)
- [empty](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#empty)
- [extend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#extend)
- [getRangeAt](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#getrangeat)
- [modify](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#modify)
- [removeAllRanges](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#removeallranges)
- [removeRange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#removerange)
- [selectAllChildren](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#selectallchildren)
- [setBaseAndExtent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#setbaseandextent)
- [setPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#setposition)
- [toString](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Selection#tostring)

## Properties

### anchorNode

• `Readonly` **anchorNode**: ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/anchorNode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21079

___

### anchorOffset

• `Readonly` **anchorOffset**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/anchorOffset)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21081

___

### focusNode

• `Readonly` **focusNode**: ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/focusNode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21083

___

### focusOffset

• `Readonly` **focusOffset**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/focusOffset)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21085

___

### isCollapsed

• `Readonly` **isCollapsed**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/isCollapsed)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21087

___

### rangeCount

• `Readonly` **rangeCount**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/rangeCount)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21089

___

### type

• `Readonly` **type**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/type)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21091

## Methods

### addRange

▸ **addRange**(`range`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/addRange)

#### Parameters

| Name | Type |
| :------ | :------ |
| `range` | [`Range`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#range) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21093

___

### collapse

▸ **collapse**(`node`, `offset?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/collapse)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `offset?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21095

___

### collapseToEnd

▸ **collapseToEnd**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/collapseToEnd)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21097

___

### collapseToStart

▸ **collapseToStart**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/collapseToStart)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21099

___

### containsNode

▸ **containsNode**(`node`, `allowPartialContainment?`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/containsNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `allowPartialContainment?` | `boolean` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21101

___

### deleteFromDocument

▸ **deleteFromDocument**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/deleteFromDocument)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21103

___

### empty

▸ **empty**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/removeAllRanges)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21105

___

### extend

▸ **extend**(`node`, `offset?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/extend)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `offset?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21107

___

### getRangeAt

▸ **getRangeAt**(`index`): [`Range`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#range)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/getRangeAt)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

[`Range`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#range)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21109

___

### modify

▸ **modify**(`alter?`, `direction?`, `granularity?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/modify)

#### Parameters

| Name | Type |
| :------ | :------ |
| `alter?` | `string` |
| `direction?` | `string` |
| `granularity?` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21111

___

### removeAllRanges

▸ **removeAllRanges**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/removeAllRanges)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21113

___

### removeRange

▸ **removeRange**(`range`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/removeRange)

#### Parameters

| Name | Type |
| :------ | :------ |
| `range` | [`Range`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#range) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21115

___

### selectAllChildren

▸ **selectAllChildren**(`node`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/selectAllChildren)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21117

___

### setBaseAndExtent

▸ **setBaseAndExtent**(`anchorNode`, `anchorOffset`, `focusNode`, `focusOffset`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/setBaseAndExtent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `anchorNode` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `anchorOffset` | `number` |
| `focusNode` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `focusOffset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21119

___

### setPosition

▸ **setPosition**(`node`, `offset?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Selection/collapse)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `offset?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21121

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21122
