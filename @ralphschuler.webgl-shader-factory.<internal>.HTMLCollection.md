# Interface: HTMLCollection

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).HTMLCollection

A generic collection (array-like object similar to arguments) of elements (in document order) and offers methods and properties for selecting from the list.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLCollection)

## Hierarchy

- [`HTMLCollectionBase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionBase)

  ↳ **`HTMLCollection`**

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollection#length)

### Methods

- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollection#item)
- [namedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollection#nameditem)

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

▸ **item**(`index`): ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Retrieves an object from various collections.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLCollection/item)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

#### Inherited from

[HTMLCollectionBase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionBase).[item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionBase#item)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9852

___

### namedItem

▸ **namedItem**(`name`): ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Retrieves a select object or an object from an options collection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLCollection/namedItem)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9862
