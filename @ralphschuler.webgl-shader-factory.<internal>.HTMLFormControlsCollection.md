# Interface: HTMLFormControlsCollection

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).HTMLFormControlsCollection

A collection of HTML form control elements.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLFormControlsCollection)

## Hierarchy

- [`HTMLCollectionBase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionBase)

  ↳ **`HTMLFormControlsCollection`**

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLFormControlsCollection#length)

### Methods

- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLFormControlsCollection#item)
- [namedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLFormControlsCollection#nameditem)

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

▸ **namedItem**(`name`): ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) \| [`RadioNodeList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#radionodelist)

Returns the item with ID or name name from the collection.

If there are multiple matching items, then a RadioNodeList object containing all those elements is returned.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLFormControlsCollection/namedItem)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) \| [`RadioNodeList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#radionodelist)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:10258
