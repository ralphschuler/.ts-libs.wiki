# Interface: HTMLAllCollection

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).HTMLAllCollection

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLAllCollection)

## Indexable

▪ [index: `number`]: [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLAllCollection#length)

### Methods

- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLAllCollection#item)
- [namedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLAllCollection#nameditem)

## Properties

### length

• `Readonly` **length**: `number`

Returns the number of elements in the collection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLAllCollection/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9387

## Methods

### item

▸ **item**(`nameOrIndex?`): ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) \| [`HTMLCollection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlcollection)

Returns the item with index index from the collection (determined by tree order).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLAllCollection/item)

#### Parameters

| Name | Type |
| :------ | :------ |
| `nameOrIndex?` | `string` |

#### Returns

``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) \| [`HTMLCollection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlcollection)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9393

___

### namedItem

▸ **namedItem**(`name`): ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) \| [`HTMLCollection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlcollection)

Returns the item with ID or name name from the collection.

If there are multiple matching items, then an HTMLCollection object containing all those elements is returned.

Only button, form, iframe, input, map, meta, object, select, and textarea elements can have a name for the purpose of this method; their name is given by the value of their name attribute.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLAllCollection/namedItem)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) \| [`HTMLCollection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlcollection)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9403
