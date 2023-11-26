# Interface: SVGTransform

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SVGTransform

SVGTransform is the interface for one of the component transformations within an SVGTransformList; thus, an SVGTransform object corresponds to a single component (e.g., scale(…) or matrix(…)) within a transform attribute.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SVGTransform)

## Table of contents

### Properties

- [SVG\_TRANSFORM\_MATRIX](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#svg_transform_matrix)
- [SVG\_TRANSFORM\_ROTATE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#svg_transform_rotate)
- [SVG\_TRANSFORM\_SCALE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#svg_transform_scale)
- [SVG\_TRANSFORM\_SKEWX](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#svg_transform_skewx)
- [SVG\_TRANSFORM\_SKEWY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#svg_transform_skewy)
- [SVG\_TRANSFORM\_TRANSLATE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#svg_transform_translate)
- [SVG\_TRANSFORM\_UNKNOWN](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#svg_transform_unknown)
- [angle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#angle)
- [matrix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#matrix)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#type)

### Methods

- [setMatrix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#setmatrix)
- [setRotate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#setrotate)
- [setScale](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#setscale)
- [setSkewX](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#setskewx)
- [setSkewY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#setskewy)
- [setTranslate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGTransform#settranslate)

## Properties

### SVG\_TRANSFORM\_MATRIX

• `Readonly` **SVG\_TRANSFORM\_MATRIX**: ``1``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20843

___

### SVG\_TRANSFORM\_ROTATE

• `Readonly` **SVG\_TRANSFORM\_ROTATE**: ``4``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20846

___

### SVG\_TRANSFORM\_SCALE

• `Readonly` **SVG\_TRANSFORM\_SCALE**: ``3``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20845

___

### SVG\_TRANSFORM\_SKEWX

• `Readonly` **SVG\_TRANSFORM\_SKEWX**: ``5``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20847

___

### SVG\_TRANSFORM\_SKEWY

• `Readonly` **SVG\_TRANSFORM\_SKEWY**: ``6``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20848

___

### SVG\_TRANSFORM\_TRANSLATE

• `Readonly` **SVG\_TRANSFORM\_TRANSLATE**: ``2``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20844

___

### SVG\_TRANSFORM\_UNKNOWN

• `Readonly` **SVG\_TRANSFORM\_UNKNOWN**: ``0``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20842

___

### angle

• `Readonly` **angle**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20833

___

### matrix

• `Readonly` **matrix**: [`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20834

___

### type

• `Readonly` **type**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20835

## Methods

### setMatrix

▸ **setMatrix**(`matrix?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `matrix?` | [`DOMMatrix2DInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMMatrix2DInit) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20836

___

### setRotate

▸ **setRotate**(`angle`, `cx`, `cy`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `angle` | `number` |
| `cx` | `number` |
| `cy` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20837

___

### setScale

▸ **setScale**(`sx`, `sy`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `sx` | `number` |
| `sy` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20838

___

### setSkewX

▸ **setSkewX**(`angle`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `angle` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20839

___

### setSkewY

▸ **setSkewY**(`angle`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `angle` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20840

___

### setTranslate

▸ **setTranslate**(`tx`, `ty`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `number` |
| `ty` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20841
