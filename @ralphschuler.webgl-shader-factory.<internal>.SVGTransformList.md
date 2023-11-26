# Interface: SVGTransformList

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SVGTransformList

The SVGTransformList defines a list of SVGTransform objects.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SVGTransformList)

## Indexable

▪ [index: `number`]: [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#length)
- [numberOfItems](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#numberofitems)

### Methods

- [appendItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#appenditem)
- [clear](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#clear)
- [consolidate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#consolidate)
- [createSVGTransformFromMatrix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#createsvgtransformfrommatrix)
- [getItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#getitem)
- [initialize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#initialize)
- [insertItemBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#insertitembefore)
- [removeItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#removeitem)
- [replaceItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransformList#replaceitem)

## Properties

### length

• `Readonly` **length**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20869

___

### numberOfItems

• `Readonly` **numberOfItems**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20870

## Methods

### appendItem

▸ **appendItem**(`newItem`): [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `newItem` | [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform) |

#### Returns

[`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20871

___

### clear

▸ **clear**(): `void`

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20872

___

### consolidate

▸ **consolidate**(): ``null`` \| [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Returns

``null`` \| [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20873

___

### createSVGTransformFromMatrix

▸ **createSVGTransformFromMatrix**(`matrix?`): [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `matrix?` | [`DOMMatrix2DInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMMatrix2DInit) |

#### Returns

[`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20874

___

### getItem

▸ **getItem**(`index`): [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

[`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20875

___

### initialize

▸ **initialize**(`newItem`): [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `newItem` | [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform) |

#### Returns

[`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20876

___

### insertItemBefore

▸ **insertItemBefore**(`newItem`, `index`): [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `newItem` | [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform) |
| `index` | `number` |

#### Returns

[`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20877

___

### removeItem

▸ **removeItem**(`index`): [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

[`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20878

___

### replaceItem

▸ **replaceItem**(`newItem`, `index`): [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `newItem` | [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform) |
| `index` | `number` |

#### Returns

[`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20879
