# Interface: ImageData

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ImageData

The underlying pixel data of an area of a <canvas> element. It is created using the ImageData() constructor or creator methods on the CanvasRenderingContext2D object associated with a canvas: createImageData() and getImageData(). It can also be used to set a part of the canvas by using putImageData().

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ImageData)

## Table of contents

### Properties

- [colorSpace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageData#colorspace)
- [data](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageData#data)
- [height](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageData#height)
- [width](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageData#width)

## Properties

### colorSpace

• `Readonly` **colorSpace**: [`PredefinedColorSpace`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#predefinedcolorspace)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ImageData/colorSpace)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14250

___

### data

• `Readonly` **data**: `Uint8ClampedArray`

Returns the one-dimensional array containing the data in RGBA order, as integers in the range 0 to 255.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ImageData/data)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14256

___

### height

• `Readonly` **height**: `number`

Returns the actual dimensions of the data in the ImageData object, in pixels.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ImageData/height)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14262

___

### width

• `Readonly` **width**: `number`

Returns the actual dimensions of the data in the ImageData object, in pixels.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ImageData/width)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14268
