# Interface: ImageBitmapRenderingContext

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ImageBitmapRenderingContext

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ImageBitmapRenderingContext)

## Table of contents

### Properties

- [canvas](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageBitmapRenderingContext#canvas)

### Methods

- [transferFromImageBitmap](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageBitmapRenderingContext#transferfromimagebitmap)

## Properties

### canvas

• `Readonly` **canvas**: [`OffscreenCanvas`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreencanvas) \| [`HTMLCanvasElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlcanvaselement)

Returns the canvas element that the context is bound to.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14229

## Methods

### transferFromImageBitmap

▸ **transferFromImageBitmap**(`bitmap`): `void`

Transfers the underlying bitmap data from imageBitmap to context, and the bitmap becomes the contents of the canvas element to which context is bound.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ImageBitmapRenderingContext/transferFromImageBitmap)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bitmap` | ``null`` \| [`ImageBitmap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmap) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14235
