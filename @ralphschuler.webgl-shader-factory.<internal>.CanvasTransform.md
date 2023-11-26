# Interface: CanvasTransform

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CanvasTransform

## Hierarchy

- **`CanvasTransform`**

  ↳ [`OffscreenCanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvasRenderingContext2D)

  ↳ [`CanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D)

## Table of contents

### Methods

- [getTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#gettransform)
- [resetTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#resettransform)
- [rotate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#rotate)
- [scale](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#scale)
- [setTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#settransform)
- [transform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#transform)
- [translate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#translate)

## Methods

### getTransform

▸ **getTransform**(): [`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/getTransform)

#### Returns

[`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5515

___

### resetTransform

▸ **resetTransform**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/resetTransform)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5517

___

### rotate

▸ **rotate**(`angle`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/rotate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `angle` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5519

___

### scale

▸ **scale**(`x`, `y`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/scale)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5521

___

### setTransform

▸ **setTransform**(`a`, `b`, `c`, `d`, `e`, `f`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/setTransform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `number` |
| `b` | `number` |
| `c` | `number` |
| `d` | `number` |
| `e` | `number` |
| `f` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5523

▸ **setTransform**(`transform?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `transform?` | [`DOMMatrix2DInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMMatrix2DInit) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5524

___

### transform

▸ **transform**(`a`, `b`, `c`, `d`, `e`, `f`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/transform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `number` |
| `b` | `number` |
| `c` | `number` |
| `d` | `number` |
| `e` | `number` |
| `f` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5526

___

### translate

▸ **translate**(`x`, `y`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/translate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5528
