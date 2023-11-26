# Interface: HTMLCollectionOf\<T\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).HTMLCollectionOf

A generic collection (array-like object similar to arguments) of elements (in document order) and offers methods and properties for selecting from the list.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLCollection)

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) |

## Hierarchy

- [`HTMLCollectionBase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionBase)

  ↳ **`HTMLCollectionOf`**

  ↳↳ [`HTMLOptionsCollection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLOptionsCollection)

## Indexable

▪ [index: `number`]: `T`

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf#length)

### Methods

- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf#item)
- [namedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf#nameditem)

## Properties

### length

• `Readonly` **length**: `number`

Sets or retrieves the number of objects in a collection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLCollection/length)

#### Inherited from

[HTMLCollectionBase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionBase).[length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionBase#length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9846

## Methods

### item

▸ **item**(`index`): ``null`` \| `T`

Retrieves an object from various collections.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLCollection/item)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

``null`` \| `T`

#### Overrides

[HTMLCollectionBase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionBase).[item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionBase#item)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9871

___

### namedItem

▸ **namedItem**(`name`): ``null`` \| `T`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

``null`` \| `T`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9872
