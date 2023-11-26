# Interface: VideoFrame

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).VideoFrame

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame)

## Table of contents

### Properties

- [codedHeight](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#codedheight)
- [codedRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#codedrect)
- [codedWidth](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#codedwidth)
- [colorSpace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#colorspace)
- [displayHeight](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#displayheight)
- [displayWidth](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#displaywidth)
- [duration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#duration)
- [format](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#format)
- [timestamp](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#timestamp)
- [visibleRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#visiblerect)

### Methods

- [allocationSize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#allocationsize)
- [clone](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#clone)
- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#close)
- [copyTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrame#copyto)

## Properties

### codedHeight

• `Readonly` **codedHeight**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/codedHeight)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22831

___

### codedRect

• `Readonly` **codedRect**: ``null`` \| [`DOMRectReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectreadonly)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/codedRect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22833

___

### codedWidth

• `Readonly` **codedWidth**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/codedWidth)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22835

___

### colorSpace

• `Readonly` **colorSpace**: [`VideoColorSpace`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#videocolorspace)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/colorSpace)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22837

___

### displayHeight

• `Readonly` **displayHeight**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/displayHeight)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22839

___

### displayWidth

• `Readonly` **displayWidth**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/displayWidth)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22841

___

### duration

• `Readonly` **duration**: ``null`` \| `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/duration)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22843

___

### format

• `Readonly` **format**: ``null`` \| [`VideoPixelFormat`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#videopixelformat)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/format)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22845

___

### timestamp

• `Readonly` **timestamp**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/timestamp)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22847

___

### visibleRect

• `Readonly` **visibleRect**: ``null`` \| [`DOMRectReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectreadonly)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/visibleRect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22849

## Methods

### allocationSize

▸ **allocationSize**(`options?`): `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/allocationSize)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`VideoFrameCopyToOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrameCopyToOptions) |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22851

___

### clone

▸ **clone**(): [`VideoFrame`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#videoframe)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/clone)

#### Returns

[`VideoFrame`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#videoframe)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22853

___

### close

▸ **close**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VideoFrame/close)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22855

___

### copyTo

▸ **copyTo**(`destination`, `options?`): `Promise`\<[`PlaneLayout`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PlaneLayout)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `destination` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |
| `options?` | [`VideoFrameCopyToOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VideoFrameCopyToOptions) |

#### Returns

`Promise`\<[`PlaneLayout`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PlaneLayout)[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22856
