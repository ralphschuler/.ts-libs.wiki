# Interface: CanvasFillStrokeStyles

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CanvasFillStrokeStyles

## Hierarchy

- **`CanvasFillStrokeStyles`**

  ↳ [`OffscreenCanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvasRenderingContext2D)

  ↳ [`CanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D)

## Table of contents

### Properties

- [fillStyle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#fillstyle)
- [strokeStyle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#strokestyle)

### Methods

- [createConicGradient](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#createconicgradient)
- [createLinearGradient](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#createlineargradient)
- [createPattern](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#createpattern)
- [createRadialGradient](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#createradialgradient)

## Properties

### fillStyle

• **fillStyle**: `string` \| [`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient) \| [`CanvasPattern`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvaspattern)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/fillStyle)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5329

___

### strokeStyle

• **strokeStyle**: `string` \| [`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient) \| [`CanvasPattern`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvaspattern)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/strokeStyle)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5331

## Methods

### createConicGradient

▸ **createConicGradient**(`startAngle`, `x`, `y`): [`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/createConicGradient)

#### Parameters

| Name | Type |
| :------ | :------ |
| `startAngle` | `number` |
| `x` | `number` |
| `y` | `number` |

#### Returns

[`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5333

___

### createLinearGradient

▸ **createLinearGradient**(`x0`, `y0`, `x1`, `y1`): [`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/createLinearGradient)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x0` | `number` |
| `y0` | `number` |
| `x1` | `number` |
| `y1` | `number` |

#### Returns

[`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5335

___

### createPattern

▸ **createPattern**(`image`, `repetition`): ``null`` \| [`CanvasPattern`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvaspattern)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/createPattern)

#### Parameters

| Name | Type |
| :------ | :------ |
| `image` | [`CanvasImageSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasimagesource) |
| `repetition` | ``null`` \| `string` |

#### Returns

``null`` \| [`CanvasPattern`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvaspattern)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5337

___

### createRadialGradient

▸ **createRadialGradient**(`x0`, `y0`, `r0`, `x1`, `y1`, `r1`): [`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/createRadialGradient)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x0` | `number` |
| `y0` | `number` |
| `r0` | `number` |
| `x1` | `number` |
| `y1` | `number` |
| `r1` | `number` |

#### Returns

[`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5339
