# Interface: NamedNodeMap

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).NamedNodeMap

A collection of Attr objects. Objects inside a NamedNodeMap are not in any particular order, unlike NodeList, although they may be accessed by an index as in an array.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NamedNodeMap)

## Indexable

▪ [index: `number`]: [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NamedNodeMap#length)

### Methods

- [getNamedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NamedNodeMap#getnameditem)
- [getNamedItemNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NamedNodeMap#getnameditemns)
- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NamedNodeMap#item)
- [removeNamedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NamedNodeMap#removenameditem)
- [removeNamedItemNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NamedNodeMap#removenameditemns)
- [setNamedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NamedNodeMap#setnameditem)
- [setNamedItemNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NamedNodeMap#setnameditemns)

## Properties

### length

• `Readonly` **length**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NamedNodeMap/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15805

## Methods

### getNamedItem

▸ **getNamedItem**(`qualifiedName`): ``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NamedNodeMap/getNamedItem)

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |

#### Returns

``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15807

___

### getNamedItemNS

▸ **getNamedItemNS**(`namespace`, `localName`): ``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NamedNodeMap/getNamedItemNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |
| `localName` | `string` |

#### Returns

``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15809

___

### item

▸ **item**(`index`): ``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NamedNodeMap/item)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15811

___

### removeNamedItem

▸ **removeNamedItem**(`qualifiedName`): [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NamedNodeMap/removeNamedItem)

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |

#### Returns

[`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15813

___

### removeNamedItemNS

▸ **removeNamedItemNS**(`namespace`, `localName`): [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NamedNodeMap/removeNamedItemNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |
| `localName` | `string` |

#### Returns

[`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15815

___

### setNamedItem

▸ **setNamedItem**(`attr`): ``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NamedNodeMap/setNamedItem)

#### Parameters

| Name | Type |
| :------ | :------ |
| `attr` | [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr) |

#### Returns

``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15817

___

### setNamedItemNS

▸ **setNamedItemNS**(`attr`): ``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NamedNodeMap/setNamedItemNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `attr` | [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr) |

#### Returns

``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15819
