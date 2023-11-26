# Interface: RadioNodeList

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).RadioNodeList

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RadioNodeList)

## Hierarchy

- [`NodeList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#nodelist)

  ↳ **`RadioNodeList`**

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RadioNodeList#length)
- [value](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RadioNodeList#value)

### Methods

- [forEach](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RadioNodeList#foreach)
- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RadioNodeList#item)

## Properties

### length

• `Readonly` **length**: `number`

Returns the number of nodes in the collection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeList/length)

#### Inherited from

NodeList.length

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16316

___

### value

• **value**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RadioNodeList/value)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18375

## Methods

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

Performs the specified action for each node in an list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`value`: [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node), `key`: `number`, `parent`: [`NodeList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#nodelist)) => `void` | A function that accepts up to three arguments. forEach calls the callbackfn function one time for each element in the list. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`void`

#### Inherited from

NodeList.forEach

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16328

___

### item

▸ **item**(`index`): ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

Returns the node with index index from the collection. The nodes are sorted in tree order.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeList/item)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

#### Inherited from

NodeList.item

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16322
