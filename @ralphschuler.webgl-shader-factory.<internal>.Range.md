# Interface: Range

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Range

A fragment of a document that can contain nodes and parts of text nodes.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range)

## Hierarchy

- [`AbstractRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#abstractrange)

  ↳ **`Range`**

## Table of contents

### Properties

- [END\_TO\_END](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#end_to_end)
- [END\_TO\_START](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#end_to_start)
- [START\_TO\_END](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#start_to_end)
- [START\_TO\_START](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#start_to_start)
- [collapsed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#collapsed)
- [commonAncestorContainer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#commonancestorcontainer)
- [endContainer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#endcontainer)
- [endOffset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#endoffset)
- [startContainer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#startcontainer)
- [startOffset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#startoffset)

### Methods

- [cloneContents](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#clonecontents)
- [cloneRange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#clonerange)
- [collapse](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#collapse)
- [compareBoundaryPoints](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#compareboundarypoints)
- [comparePoint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#comparepoint)
- [createContextualFragment](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#createcontextualfragment)
- [deleteContents](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#deletecontents)
- [detach](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#detach)
- [extractContents](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#extractcontents)
- [getBoundingClientRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#getboundingclientrect)
- [getClientRects](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#getclientrects)
- [insertNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#insertnode)
- [intersectsNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#intersectsnode)
- [isPointInRange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#ispointinrange)
- [selectNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#selectnode)
- [selectNodeContents](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#selectnodecontents)
- [setEnd](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#setend)
- [setEndAfter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#setendafter)
- [setEndBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#setendbefore)
- [setStart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#setstart)
- [setStartAfter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#setstartafter)
- [setStartBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#setstartbefore)
- [surroundContents](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#surroundcontents)
- [toString](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Range#tostring)

## Properties

### END\_TO\_END

• `Readonly` **END\_TO\_END**: ``2``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18452

___

### END\_TO\_START

• `Readonly` **END\_TO\_START**: ``3``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18453

___

### START\_TO\_END

• `Readonly` **START\_TO\_END**: ``1``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18451

___

### START\_TO\_START

• `Readonly` **START\_TO\_START**: ``0``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18450

___

### collapsed

• `Readonly` **collapsed**: `boolean`

Returns true if range is collapsed, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AbstractRange/collapsed)

#### Inherited from

AbstractRange.collapsed

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2353

___

### commonAncestorContainer

• `Readonly` **commonAncestorContainer**: [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

Returns the node, furthest away from the document, that is an ancestor of both range's start node and end node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/commonAncestorContainer)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18394

___

### endContainer

• `Readonly` **endContainer**: [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

Returns range's end node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AbstractRange/endContainer)

#### Inherited from

AbstractRange.endContainer

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2359

___

### endOffset

• `Readonly` **endOffset**: `number`

Returns range's end offset.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AbstractRange/endOffset)

#### Inherited from

AbstractRange.endOffset

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2365

___

### startContainer

• `Readonly` **startContainer**: [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

Returns range's start node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AbstractRange/startContainer)

#### Inherited from

AbstractRange.startContainer

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2371

___

### startOffset

• `Readonly` **startOffset**: `number`

Returns range's start offset.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AbstractRange/startOffset)

#### Inherited from

AbstractRange.startOffset

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2377

## Methods

### cloneContents

▸ **cloneContents**(): [`DocumentFragment`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#documentfragment)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/cloneContents)

#### Returns

[`DocumentFragment`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#documentfragment)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18396

___

### cloneRange

▸ **cloneRange**(): [`Range`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#range)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/cloneRange)

#### Returns

[`Range`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#range)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18398

___

### collapse

▸ **collapse**(`toStart?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/collapse)

#### Parameters

| Name | Type |
| :------ | :------ |
| `toStart?` | `boolean` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18400

___

### compareBoundaryPoints

▸ **compareBoundaryPoints**(`how`, `sourceRange`): `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/compareBoundaryPoints)

#### Parameters

| Name | Type |
| :------ | :------ |
| `how` | `number` |
| `sourceRange` | [`Range`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#range) |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18402

___

### comparePoint

▸ **comparePoint**(`node`, `offset`): `number`

Returns −1 if the point is before the range, 0 if the point is in the range, and 1 if the point is after the range.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/comparePoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `offset` | `number` |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18408

___

### createContextualFragment

▸ **createContextualFragment**(`fragment`): [`DocumentFragment`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#documentfragment)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/createContextualFragment)

#### Parameters

| Name | Type |
| :------ | :------ |
| `fragment` | `string` |

#### Returns

[`DocumentFragment`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#documentfragment)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18410

___

### deleteContents

▸ **deleteContents**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/deleteContents)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18412

___

### detach

▸ **detach**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/detach)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18414

___

### extractContents

▸ **extractContents**(): [`DocumentFragment`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#documentfragment)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/extractContents)

#### Returns

[`DocumentFragment`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#documentfragment)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18416

___

### getBoundingClientRect

▸ **getBoundingClientRect**(): [`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/getBoundingClientRect)

#### Returns

[`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18418

___

### getClientRects

▸ **getClientRects**(): [`DOMRectList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectlist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/getClientRects)

#### Returns

[`DOMRectList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectlist)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18420

___

### insertNode

▸ **insertNode**(`node`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/insertNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18422

___

### intersectsNode

▸ **intersectsNode**(`node`): `boolean`

Returns whether range intersects node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/intersectsNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18428

___

### isPointInRange

▸ **isPointInRange**(`node`, `offset`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/isPointInRange)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `offset` | `number` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18430

___

### selectNode

▸ **selectNode**(`node`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/selectNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18432

___

### selectNodeContents

▸ **selectNodeContents**(`node`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/selectNodeContents)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18434

___

### setEnd

▸ **setEnd**(`node`, `offset`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/setEnd)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `offset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18436

___

### setEndAfter

▸ **setEndAfter**(`node`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/setEndAfter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18438

___

### setEndBefore

▸ **setEndBefore**(`node`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/setEndBefore)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18440

___

### setStart

▸ **setStart**(`node`, `offset`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/setStart)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `offset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18442

___

### setStartAfter

▸ **setStartAfter**(`node`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/setStartAfter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18444

___

### setStartBefore

▸ **setStartBefore**(`node`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/setStartBefore)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18446

___

### surroundContents

▸ **surroundContents**(`newParent`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Range/surroundContents)

#### Parameters

| Name | Type |
| :------ | :------ |
| `newParent` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18448

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18449
