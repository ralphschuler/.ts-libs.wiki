# Interface: Path2D

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Path2D

This Canvas 2D API interface is used to declare a path that can then be used on a CanvasRenderingContext2D object. The path methods of the CanvasRenderingContext2D interface are also present on this interface, which gives you the convenience of being able to retain and replay your path whenever desired.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Path2D)

## Hierarchy

- [`CanvasPath`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath)

  ↳ **`Path2D`**

## Table of contents

### Methods

- [addPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#addpath)
- [arc](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#arc)
- [arcTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#arcto)
- [bezierCurveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#beziercurveto)
- [closePath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#closepath)
- [ellipse](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#ellipse)
- [lineTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#lineto)
- [moveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#moveto)
- [quadraticCurveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#quadraticcurveto)
- [rect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#rect)
- [roundRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D#roundrect)

## Methods

### addPath

▸ **addPath**(`path`, `transform?`): `void`

Adds to the path the path given by the argument.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Path2D/addPath)

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | [`Path2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#path2d) |
| `transform?` | [`DOMMatrix2DInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMMatrix2DInit) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16841

___

### arc

▸ **arc**(`x`, `y`, `radius`, `startAngle`, `endAngle`, `counterclockwise?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/arc)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |
| `radius` | `number` |
| `startAngle` | `number` |
| `endAngle` | `number` |
| `counterclockwise?` | `boolean` |

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[arc](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#arc)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5388

___

### arcTo

▸ **arcTo**(`x1`, `y1`, `x2`, `y2`, `radius`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/arcTo)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x1` | `number` |
| `y1` | `number` |
| `x2` | `number` |
| `y2` | `number` |
| `radius` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[arcTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#arcto)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5390

___

### bezierCurveTo

▸ **bezierCurveTo**(`cp1x`, `cp1y`, `cp2x`, `cp2y`, `x`, `y`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/bezierCurveTo)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cp1x` | `number` |
| `cp1y` | `number` |
| `cp2x` | `number` |
| `cp2y` | `number` |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[bezierCurveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#beziercurveto)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5392

___

### closePath

▸ **closePath**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/closePath)

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[closePath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#closepath)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5394

___

### ellipse

▸ **ellipse**(`x`, `y`, `radiusX`, `radiusY`, `rotation`, `startAngle`, `endAngle`, `counterclockwise?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/ellipse)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |
| `radiusX` | `number` |
| `radiusY` | `number` |
| `rotation` | `number` |
| `startAngle` | `number` |
| `endAngle` | `number` |
| `counterclockwise?` | `boolean` |

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[ellipse](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#ellipse)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5396

___

### lineTo

▸ **lineTo**(`x`, `y`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/lineTo)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[lineTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#lineto)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5398

___

### moveTo

▸ **moveTo**(`x`, `y`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/moveTo)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[moveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#moveto)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5400

___

### quadraticCurveTo

▸ **quadraticCurveTo**(`cpx`, `cpy`, `x`, `y`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/quadraticCurveTo)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cpx` | `number` |
| `cpy` | `number` |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[quadraticCurveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#quadraticcurveto)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5402

___

### rect

▸ **rect**(`x`, `y`, `w`, `h`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/rect)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |
| `w` | `number` |
| `h` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[rect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#rect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5404

___

### roundRect

▸ **roundRect**(`x`, `y`, `w`, `h`, `radii?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/roundRect)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |
| `w` | `number` |
| `h` | `number` |
| `radii?` | `number` \| [`DOMPointInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMPointInit) \| (`number` \| [`DOMPointInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMPointInit))[] |

#### Returns

`void`

#### Inherited from

[CanvasPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath).[roundRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#roundrect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5406
