# Interface: CanvasRenderingContext2D

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CanvasRenderingContext2D

The CanvasRenderingContext2D interface, part of the Canvas API, provides the 2D rendering context for the drawing surface of a <canvas> element. It is used for drawing shapes, text, images, and other objects.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D)

## Hierarchy

- [`CanvasCompositing`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasCompositing)

- [`CanvasDrawImage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawImage)

- [`CanvasDrawPath`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath)

- [`CanvasFillStrokeStyles`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles)

- [`CanvasFilters`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFilters)

- [`CanvasImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData)

- [`CanvasImageSmoothing`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageSmoothing)

- [`CanvasPath`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPath)

- [`CanvasPathDrawingStyles`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles)

- [`CanvasRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRect)

- [`CanvasShadowStyles`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasShadowStyles)

- [`CanvasState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasState)

- [`CanvasText`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasText)

- [`CanvasTextDrawingStyles`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles)

- [`CanvasTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform)

- [`CanvasUserInterface`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasUserInterface)

  ↳ **`CanvasRenderingContext2D`**

## Table of contents

### Properties

- [canvas](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#canvas)
- [direction](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#direction)
- [fillStyle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#fillstyle)
- [filter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#filter)
- [font](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#font)
- [fontKerning](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#fontkerning)
- [globalAlpha](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#globalalpha)
- [globalCompositeOperation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#globalcompositeoperation)
- [imageSmoothingEnabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#imagesmoothingenabled)
- [imageSmoothingQuality](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#imagesmoothingquality)
- [lineCap](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#linecap)
- [lineDashOffset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#linedashoffset)
- [lineJoin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#linejoin)
- [lineWidth](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#linewidth)
- [miterLimit](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#miterlimit)
- [shadowBlur](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#shadowblur)
- [shadowColor](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#shadowcolor)
- [shadowOffsetX](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#shadowoffsetx)
- [shadowOffsetY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#shadowoffsety)
- [strokeStyle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#strokestyle)
- [textAlign](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#textalign)
- [textBaseline](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#textbaseline)

### Methods

- [arc](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#arc)
- [arcTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#arcto)
- [beginPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#beginpath)
- [bezierCurveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#beziercurveto)
- [clearRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#clearrect)
- [clip](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#clip)
- [closePath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#closepath)
- [createConicGradient](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#createconicgradient)
- [createImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#createimagedata)
- [createLinearGradient](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#createlineargradient)
- [createPattern](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#createpattern)
- [createRadialGradient](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#createradialgradient)
- [drawFocusIfNeeded](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#drawfocusifneeded)
- [drawImage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#drawimage)
- [ellipse](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#ellipse)
- [fill](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#fill)
- [fillRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#fillrect)
- [fillText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#filltext)
- [getContextAttributes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#getcontextattributes)
- [getImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#getimagedata)
- [getLineDash](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#getlinedash)
- [getTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#gettransform)
- [isPointInPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#ispointinpath)
- [isPointInStroke](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#ispointinstroke)
- [lineTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#lineto)
- [measureText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#measuretext)
- [moveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#moveto)
- [putImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#putimagedata)
- [quadraticCurveTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#quadraticcurveto)
- [rect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#rect)
- [reset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#reset)
- [resetTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#resettransform)
- [restore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#restore)
- [rotate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#rotate)
- [roundRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#roundrect)
- [save](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#save)
- [scale](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#scale)
- [setLineDash](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#setlinedash)
- [setTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#settransform)
- [stroke](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#stroke)
- [strokeRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#strokerect)
- [strokeText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#stroketext)
- [transform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#transform)
- [translate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2D#translate)

## Properties

### canvas

• `Readonly` **canvas**: [`HTMLCanvasElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlcanvaselement)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/canvas)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5461

___

### direction

• **direction**: [`CanvasDirection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasdirection)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/direction)

#### Inherited from

[CanvasTextDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles).[direction](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles#direction)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5502

___

### fillStyle

• **fillStyle**: `string` \| [`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient) \| [`CanvasPattern`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvaspattern)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/fillStyle)

#### Inherited from

[CanvasFillStrokeStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles).[fillStyle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#fillstyle)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5329

___

### filter

• **filter**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/filter)

#### Inherited from

[CanvasFilters](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFilters).[filter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFilters#filter)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5344

___

### font

• **font**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/font)

#### Inherited from

[CanvasTextDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles).[font](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles#font)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5504

___

### fontKerning

• **fontKerning**: [`CanvasFontKerning`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasfontkerning)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/fontKerning)

#### Inherited from

[CanvasTextDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles).[fontKerning](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles#fontkerning)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5506

___

### globalAlpha

• **globalAlpha**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/globalAlpha)

#### Inherited from

[CanvasCompositing](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasCompositing).[globalAlpha](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasCompositing#globalalpha)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5295

___

### globalCompositeOperation

• **globalCompositeOperation**: [`GlobalCompositeOperation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#globalcompositeoperation)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation)

#### Inherited from

[CanvasCompositing](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasCompositing).[globalCompositeOperation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasCompositing#globalcompositeoperation)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5297

___

### imageSmoothingEnabled

• **imageSmoothingEnabled**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/imageSmoothingEnabled)

#### Inherited from

[CanvasImageSmoothing](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageSmoothing).[imageSmoothingEnabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageSmoothing#imagesmoothingenabled)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5381

___

### imageSmoothingQuality

• **imageSmoothingQuality**: [`ImageSmoothingQuality`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagesmoothingquality)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/imageSmoothingQuality)

#### Inherited from

[CanvasImageSmoothing](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageSmoothing).[imageSmoothingQuality](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageSmoothing#imagesmoothingquality)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5383

___

### lineCap

• **lineCap**: [`CanvasLineCap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvaslinecap)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/lineCap)

#### Inherited from

[CanvasPathDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles).[lineCap](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles#linecap)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5411

___

### lineDashOffset

• **lineDashOffset**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/lineDashOffset)

#### Inherited from

[CanvasPathDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles).[lineDashOffset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles#linedashoffset)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5413

___

### lineJoin

• **lineJoin**: [`CanvasLineJoin`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvaslinejoin)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/lineJoin)

#### Inherited from

[CanvasPathDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles).[lineJoin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles#linejoin)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5415

___

### lineWidth

• **lineWidth**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/lineWidth)

#### Inherited from

[CanvasPathDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles).[lineWidth](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles#linewidth)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5417

___

### miterLimit

• **miterLimit**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/miterLimit)

#### Inherited from

[CanvasPathDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles).[miterLimit](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles#miterlimit)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5419

___

### shadowBlur

• **shadowBlur**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/shadowBlur)

#### Inherited from

[CanvasShadowStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasShadowStyles).[shadowBlur](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasShadowStyles#shadowblur)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5473

___

### shadowColor

• **shadowColor**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/shadowColor)

#### Inherited from

[CanvasShadowStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasShadowStyles).[shadowColor](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasShadowStyles#shadowcolor)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5475

___

### shadowOffsetX

• **shadowOffsetX**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/shadowOffsetX)

#### Inherited from

[CanvasShadowStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasShadowStyles).[shadowOffsetX](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasShadowStyles#shadowoffsetx)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5477

___

### shadowOffsetY

• **shadowOffsetY**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/shadowOffsetY)

#### Inherited from

[CanvasShadowStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasShadowStyles).[shadowOffsetY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasShadowStyles#shadowoffsety)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5479

___

### strokeStyle

• **strokeStyle**: `string` \| [`CanvasGradient`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasgradient) \| [`CanvasPattern`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvaspattern)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/strokeStyle)

#### Inherited from

[CanvasFillStrokeStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles).[strokeStyle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#strokestyle)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5331

___

### textAlign

• **textAlign**: [`CanvasTextAlign`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvastextalign)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/textAlign)

#### Inherited from

[CanvasTextDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles).[textAlign](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles#textalign)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5508

___

### textBaseline

• **textBaseline**: [`CanvasTextBaseline`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvastextbaseline)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/textBaseline)

#### Inherited from

[CanvasTextDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles).[textBaseline](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTextDrawingStyles#textbaseline)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5510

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

### beginPath

▸ **beginPath**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/beginPath)

#### Returns

`void`

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[beginPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#beginpath)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5309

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

### clearRect

▸ **clearRect**(`x`, `y`, `w`, `h`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/clearRect)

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

[CanvasRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRect).[clearRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRect#clearrect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5447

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

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[clip](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#clip)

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

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[clip](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#clip)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5312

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

#### Inherited from

[CanvasFillStrokeStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles).[createConicGradient](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#createconicgradient)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5333

___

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

#### Inherited from

[CanvasImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData).[createImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData#createimagedata)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5370

▸ **createImageData**(`imagedata`): [`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata)

#### Parameters

| Name | Type |
| :------ | :------ |
| `imagedata` | [`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata) |

#### Returns

[`ImageData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagedata)

#### Inherited from

[CanvasImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData).[createImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData#createimagedata)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5371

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

#### Inherited from

[CanvasFillStrokeStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles).[createLinearGradient](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#createlineargradient)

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

#### Inherited from

[CanvasFillStrokeStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles).[createPattern](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#createpattern)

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

#### Inherited from

[CanvasFillStrokeStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles).[createRadialGradient](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasFillStrokeStyles#createradialgradient)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5339

___

### drawFocusIfNeeded

▸ **drawFocusIfNeeded**(`element`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/drawFocusIfNeeded)

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) |

#### Returns

`void`

#### Inherited from

[CanvasUserInterface](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasUserInterface).[drawFocusIfNeeded](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasUserInterface#drawfocusifneeded)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5533

▸ **drawFocusIfNeeded**(`path`, `element`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | [`Path2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#path2d) |
| `element` | [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) |

#### Returns

`void`

#### Inherited from

[CanvasUserInterface](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasUserInterface).[drawFocusIfNeeded](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasUserInterface#drawfocusifneeded)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5534

___

### drawImage

▸ **drawImage**(`image`, `dx`, `dy`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/drawImage)

#### Parameters

| Name | Type |
| :------ | :------ |
| `image` | [`CanvasImageSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasimagesource) |
| `dx` | `number` |
| `dy` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasDrawImage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawImage).[drawImage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawImage#drawimage)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5302

▸ **drawImage**(`image`, `dx`, `dy`, `dw`, `dh`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `image` | [`CanvasImageSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasimagesource) |
| `dx` | `number` |
| `dy` | `number` |
| `dw` | `number` |
| `dh` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasDrawImage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawImage).[drawImage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawImage#drawimage)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5303

▸ **drawImage**(`image`, `sx`, `sy`, `sw`, `sh`, `dx`, `dy`, `dw`, `dh`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `image` | [`CanvasImageSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasimagesource) |
| `sx` | `number` |
| `sy` | `number` |
| `sw` | `number` |
| `sh` | `number` |
| `dx` | `number` |
| `dy` | `number` |
| `dw` | `number` |
| `dh` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasDrawImage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawImage).[drawImage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawImage#drawimage)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5304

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

### fill

▸ **fill**(`fillRule?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/fill)

#### Parameters

| Name | Type |
| :------ | :------ |
| `fillRule?` | [`CanvasFillRule`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#canvasfillrule) |

#### Returns

`void`

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[fill](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#fill)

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

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[fill](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#fill)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5315

___

### fillRect

▸ **fillRect**(`x`, `y`, `w`, `h`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/fillRect)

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

[CanvasRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRect).[fillRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRect#fillrect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5449

___

### fillText

▸ **fillText**(`text`, `x`, `y`, `maxWidth?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/fillText)

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `x` | `number` |
| `y` | `number` |
| `maxWidth?` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasText).[fillText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasText#filltext)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5493

___

### getContextAttributes

▸ **getContextAttributes**(): [`CanvasRenderingContext2DSettings`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2DSettings)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/getContextAttributes)

#### Returns

[`CanvasRenderingContext2DSettings`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRenderingContext2DSettings)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5463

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

#### Inherited from

[CanvasImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData).[getImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData#getimagedata)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5373

___

### getLineDash

▸ **getLineDash**(): `number`[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/getLineDash)

#### Returns

`number`[]

#### Inherited from

[CanvasPathDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles).[getLineDash](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles#getlinedash)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5421

___

### getTransform

▸ **getTransform**(): [`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/getTransform)

#### Returns

[`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

#### Inherited from

[CanvasTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform).[getTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#gettransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5515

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

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[isPointInPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#ispointinpath)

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

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[isPointInPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#ispointinpath)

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

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[isPointInStroke](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#ispointinstroke)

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

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[isPointInStroke](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#ispointinstroke)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5321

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

### measureText

▸ **measureText**(`text`): [`TextMetrics`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#textmetrics)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/measureText)

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |

#### Returns

[`TextMetrics`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#textmetrics)

#### Inherited from

[CanvasText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasText).[measureText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasText#measuretext)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5495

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

#### Inherited from

[CanvasImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData).[putImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData#putimagedata)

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

#### Inherited from

[CanvasImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData).[putImageData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasImageData#putimagedata)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5376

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

### reset

▸ **reset**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/reset)

#### Returns

`void`

#### Inherited from

[CanvasState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasState).[reset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasState#reset)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5484

___

### resetTransform

▸ **resetTransform**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/resetTransform)

#### Returns

`void`

#### Inherited from

[CanvasTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform).[resetTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#resettransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5517

___

### restore

▸ **restore**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/restore)

#### Returns

`void`

#### Inherited from

[CanvasState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasState).[restore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasState#restore)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5486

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

#### Inherited from

[CanvasTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform).[rotate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#rotate)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5519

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

___

### save

▸ **save**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/save)

#### Returns

`void`

#### Inherited from

[CanvasState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasState).[save](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasState#save)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5488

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

#### Inherited from

[CanvasTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform).[scale](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#scale)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5521

___

### setLineDash

▸ **setLineDash**(`segments`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/setLineDash)

#### Parameters

| Name | Type |
| :------ | :------ |
| `segments` | `number`[] |

#### Returns

`void`

#### Inherited from

[CanvasPathDrawingStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles).[setLineDash](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasPathDrawingStyles#setlinedash)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5423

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

#### Inherited from

[CanvasTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform).[setTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#settransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5523

▸ **setTransform**(`transform?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `transform?` | [`DOMMatrix2DInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMMatrix2DInit) |

#### Returns

`void`

#### Inherited from

[CanvasTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform).[setTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#settransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5524

___

### stroke

▸ **stroke**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/stroke)

#### Returns

`void`

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[stroke](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#stroke)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5323

▸ **stroke**(`path`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | [`Path2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#path2d) |

#### Returns

`void`

#### Inherited from

[CanvasDrawPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath).[stroke](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasDrawPath#stroke)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5324

___

### strokeRect

▸ **strokeRect**(`x`, `y`, `w`, `h`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/strokeRect)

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

[CanvasRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRect).[strokeRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasRect#strokerect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5451

___

### strokeText

▸ **strokeText**(`text`, `x`, `y`, `maxWidth?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/strokeText)

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `x` | `number` |
| `y` | `number` |
| `maxWidth?` | `number` |

#### Returns

`void`

#### Inherited from

[CanvasText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasText).[strokeText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasText#stroketext)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5497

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

#### Inherited from

[CanvasTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform).[transform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#transform)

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

#### Inherited from

[CanvasTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform).[translate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CanvasTransform#translate)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5528
