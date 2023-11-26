# Interface: CanvasPath

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CanvasPath

## Hierarchy

- **`CanvasPath`**

  ↳ [`OffscreenCanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvasRenderingContext2D)

  ↳ [`CanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D)

  ↳ [`Path2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Path2D)

## Table of contents

### Methods

- [arc](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#arc)
- [arcTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#arcto)
- [bezierCurveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#beziercurveto)
- [closePath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#closepath)
- [ellipse](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#ellipse)
- [lineTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#lineto)
- [moveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#moveto)
- [quadraticCurveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#quadraticcurveto)
- [rect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#rect)
- [roundRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath#roundrect)

## Methods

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

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5392

___

### closePath

▸ **closePath**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/closePath)

#### Returns

`void`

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

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5406
