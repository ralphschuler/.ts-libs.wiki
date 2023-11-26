# Interface: NodeListOf\<TNode\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).NodeListOf

## Type parameters

| Name | Type |
| :------ | :------ |
| `TNode` | extends [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

## Hierarchy

- [`NodeList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#nodelist)

  ↳ **`NodeListOf`**

## Indexable

▪ [index: `number`]: `TNode`

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf#length)

### Methods

- [forEach](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf#foreach)
- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf#item)

## Properties

### length

• `Readonly` **length**: `number`

Returns the number of nodes in the collection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeList/length)

#### Inherited from

NodeList.length

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16316

## Methods

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

Performs the specified action for each node in an list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`value`: `TNode`, `key`: `number`, `parent`: [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<`TNode`\>) => `void` | A function that accepts up to three arguments. forEach calls the callbackfn function one time for each element in the list. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`void`

#### Overrides

NodeList.forEach

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16344

___

### item

▸ **item**(`index`): `TNode`

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`TNode`

#### Overrides

NodeList.item

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16338
