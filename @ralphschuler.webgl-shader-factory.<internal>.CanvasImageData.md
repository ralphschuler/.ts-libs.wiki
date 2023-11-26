# Interface: CanvasImageData

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CanvasImageData

## Hierarchy

- **`CanvasImageData`**

  ↳ [`OffscreenCanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvasRenderingContext2D)

  ↳ [`CanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D)

## Table of contents

### Methods

- [createImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData#createimagedata)
- [getImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData#getimagedata)
- [putImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData#putimagedata)

## Methods

### createImageData

▸ **createImageData**(`sw`, `sh`, `settings?`): [`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/createImageData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `sw` | `number` |
| `sh` | `number` |
| `settings?` | [`ImageDataSettings`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageDataSettings) |

#### Returns

[`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5370

▸ **createImageData**(`imagedata`): [`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata)

#### Parameters

| Name | Type |
| :------ | :------ |
| `imagedata` | [`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata) |

#### Returns

[`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5371

___

### getImageData

▸ **getImageData**(`sx`, `sy`, `sw`, `sh`, `settings?`): [`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/getImageData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `sx` | `number` |
| `sy` | `number` |
| `sw` | `number` |
| `sh` | `number` |
| `settings?` | [`ImageDataSettings`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageDataSettings) |

#### Returns

[`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5373

___

### putImageData

▸ **putImageData**(`imagedata`, `dx`, `dy`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/putImageData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `imagedata` | [`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata) |
| `dx` | `number` |
| `dy` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5375

▸ **putImageData**(`imagedata`, `dx`, `dy`, `dirtyX`, `dirtyY`, `dirtyWidth`, `dirtyHeight`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `imagedata` | [`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata) |
| `dx` | `number` |
| `dy` | `number` |
| `dirtyX` | `number` |
| `dirtyY` | `number` |
| `dirtyWidth` | `number` |
| `dirtyHeight` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5376
