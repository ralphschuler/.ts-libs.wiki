# Interface: CanvasDrawPath

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CanvasDrawPath

## Hierarchy

- **`CanvasDrawPath`**

  ↳ [`OffscreenCanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvasRenderingContext2D)

  ↳ [`CanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D)

## Table of contents

### Methods

- [beginPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#beginpath)
- [clip](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#clip)
- [fill](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#fill)
- [isPointInPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#ispointinpath)
- [isPointInStroke](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#ispointinstroke)
- [stroke](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#stroke)

## Methods

### beginPath

▸ **beginPath**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/beginPath)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5309

___

### clip

▸ **clip**(`fillRule?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/clip)

#### Parameters

| Name | Type |
| :------ | :------ |
| `fillRule?` | [`CanvasFillRule`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasfillrule) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5311

▸ **clip**(`path`, `fillRule?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | [`Path2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#path2d) |
| `fillRule?` | [`CanvasFillRule`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasfillrule) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5312

___

### fill

▸ **fill**(`fillRule?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/fill)

#### Parameters

| Name | Type |
| :------ | :------ |
| `fillRule?` | [`CanvasFillRule`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasfillrule) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5314

▸ **fill**(`path`, `fillRule?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | [`Path2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#path2d) |
| `fillRule?` | [`CanvasFillRule`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasfillrule) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5315

___

### isPointInPath

▸ **isPointInPath**(`x`, `y`, `fillRule?`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/isPointInPath)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |
| `fillRule?` | [`CanvasFillRule`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasfillrule) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5317

▸ **isPointInPath**(`path`, `x`, `y`, `fillRule?`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | [`Path2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#path2d) |
| `x` | `number` |
| `y` | `number` |
| `fillRule?` | [`CanvasFillRule`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasfillrule) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5318

___

### isPointInStroke

▸ **isPointInStroke**(`x`, `y`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/isPointInStroke)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5320

▸ **isPointInStroke**(`path`, `x`, `y`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | [`Path2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#path2d) |
| `x` | `number` |
| `y` | `number` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5321

___

### stroke

▸ **stroke**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/stroke)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5323

▸ **stroke**(`path`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | [`Path2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#path2d) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5324
