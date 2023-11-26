# Interface: HTMLOptionsCollection

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).HTMLOptionsCollection

HTMLOptionsCollection is an interface representing a collection of HTML option elements (in document order) and offers methods and properties for traversing the list as well as optionally altering its items. This type is returned solely by the "options" property of select.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLOptionsCollection)

## Hierarchy

- [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`HTMLOptionElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmloptionelement)\>

  ↳ **`HTMLOptionsCollection`**

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLOptionsCollection#length)
- [selectedIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLOptionsCollection#selectedindex)

### Methods

- [add](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLOptionsCollection#add)
- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLOptionsCollection#item)
- [namedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLOptionsCollection#nameditem)
- [remove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLOptionsCollection#remove)

## Properties

### length

• **length**: `number`

Returns the number of elements in the collection.

When set to a smaller number, truncates the number of option elements in the corresponding container.

When set to a greater number, adds new blank option elements to that container.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLOptionsCollection/length)

#### Overrides

[HTMLCollectionOf](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf).[length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf#length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12010

___

### selectedIndex

• **selectedIndex**: `number`

Returns the index of the first selected item, if any, or −1 if there is no selected item.

Can be set, to change the selection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLOptionsCollection/selectedIndex)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12018

## Methods

### add

▸ **add**(`element`, `before?`): `void`

Inserts element before the node given by before.

The before argument can be a number, in which case element is inserted before the item with that number, or an element from the collection, in which case element is inserted before that element.

If before is omitted, null, or a number out of range, then element will be added at the end of the list.

This method will throw a "HierarchyRequestError" DOMException if element is an ancestor of the element into which it is to be inserted.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLOptionsCollection/add)

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | [`HTMLOptGroupElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmloptgroupelement) \| [`HTMLOptionElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmloptionelement) |
| `before?` | ``null`` \| `number` \| [`HTMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlelement) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12030

___

### item

▸ **item**(`index`): ``null`` \| [`HTMLOptionElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmloptionelement)

Retrieves an object from various collections.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLCollection/item)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

``null`` \| [`HTMLOptionElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmloptionelement)

#### Inherited from

[HTMLCollectionOf](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf).[item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf#item)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9871

___

### namedItem

▸ **namedItem**(`name`): ``null`` \| [`HTMLOptionElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmloptionelement)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

``null`` \| [`HTMLOptionElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmloptionelement)

#### Inherited from

[HTMLCollectionOf](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf).[namedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf#nameditem)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9872

___

### remove

▸ **remove**(`index`): `void`

Removes the item with index index from the collection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLOptionsCollection/remove)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12036
