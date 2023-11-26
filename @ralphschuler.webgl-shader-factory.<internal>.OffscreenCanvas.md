# Interface: OffscreenCanvas

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).OffscreenCanvas

[MDN Reference](https://developer.mozilla.org/docs/Web/API/OffscreenCanvas)

## Hierarchy

- `EventTarget`

  ↳ **`OffscreenCanvas`**

## Table of contents

### Properties

- [height](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#height)
- [oncontextlost](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#oncontextlost)
- [oncontextrestored](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#oncontextrestored)
- [width](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#width)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#addeventlistener)
- [convertToBlob](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#converttoblob)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#dispatchevent)
- [getContext](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#getcontext)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#removeeventlistener)
- [transferToImageBitmap](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvas#transfertoimagebitmap)

## Properties

### height

• **height**: `number`

These attributes return the dimensions of the OffscreenCanvas object's bitmap.

They can be set, to replace the bitmap with a new, transparent black bitmap of the specified dimensions (effectively resizing it).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/OffscreenCanvas/height)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16582

___

### oncontextlost

• **oncontextlost**: ``null`` \| (`this`: [`OffscreenCanvas`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreencanvas), `ev`: `Event`) => `any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16583

___

### oncontextrestored

• **oncontextrestored**: ``null`` \| (`this`: [`OffscreenCanvas`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreencanvas), `ev`: `Event`) => `any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16584

___

### width

• **width**: `number`

These attributes return the dimensions of the OffscreenCanvas object's bitmap.

They can be set, to replace the bitmap with a new, transparent black bitmap of the specified dimensions (effectively resizing it).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/OffscreenCanvas/width)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16592

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`OffscreenCanvasEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvasEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`OffscreenCanvas`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreencanvas), `ev`: [`OffscreenCanvasEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvasEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16621

▸ **addEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16622

___

### convertToBlob

▸ **convertToBlob**(`options?`): `Promise`\<`Blob`\>

Returns a promise that will fulfill with a new Blob object representing a file containing the image in the OffscreenCanvas object.

The argument, if provided, is a dictionary that controls the encoding options of the image file to be created. The type field specifies the file format and has a default value of "image/png"; that type is also used if the requested type isn't supported. If the image format supports variable quality (such as "image/jpeg"), then the quality field is a number in the range 0.0 to 1.0 inclusive indicating the desired quality level for the resulting image.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/OffscreenCanvas/convertToBlob)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ImageEncodeOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageEncodeOptions) |

#### Returns

`Promise`\<`Blob`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16600

___

### dispatchEvent

▸ **dispatchEvent**(`event`): `boolean`

Dispatches a synthetic event event to target and returns true if either event's cancelable attribute value is false or its preventDefault() method was not invoked, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/dispatchEvent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |

#### Returns

`boolean`

#### Inherited from

EventTarget.dispatchEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8217

___

### getContext

▸ **getContext**(`contextId`, `options?`): ``null`` \| [`OffscreenCanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreencanvasrenderingcontext2d)

Returns an object that exposes an API for drawing on the OffscreenCanvas object. contextId specifies the desired API: "2d", "bitmaprenderer", "webgl", or "webgl2". options is handled by that API.

This specification defines the "2d" context below, which is similar but distinct from the "2d" context that is created from a canvas element. The WebGL specifications define the "webgl" and "webgl2" contexts. [WEBGL]

Returns null if the canvas has already been initialized with another context type (e.g., trying to get a "2d" context after getting a "webgl" context).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/OffscreenCanvas/getContext)

#### Parameters

| Name | Type |
| :------ | :------ |
| `contextId` | ``"2d"`` |
| `options?` | `any` |

#### Returns

``null`` \| [`OffscreenCanvasRenderingContext2D`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreencanvasrenderingcontext2d)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16610

▸ **getContext**(`contextId`, `options?`): ``null`` \| [`ImageBitmapRenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmaprenderingcontext)

#### Parameters

| Name | Type |
| :------ | :------ |
| `contextId` | ``"bitmaprenderer"`` |
| `options?` | `any` |

#### Returns

``null`` \| [`ImageBitmapRenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmaprenderingcontext)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16611

▸ **getContext**(`contextId`, `options?`): ``null`` \| [`WebGLRenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webglrenderingcontext)

#### Parameters

| Name | Type |
| :------ | :------ |
| `contextId` | ``"webgl"`` |
| `options?` | `any` |

#### Returns

``null`` \| [`WebGLRenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webglrenderingcontext)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16612

▸ **getContext**(`contextId`, `options?`): ``null`` \| [`WebGL2RenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgl2renderingcontext)

#### Parameters

| Name | Type |
| :------ | :------ |
| `contextId` | ``"webgl2"`` |
| `options?` | `any` |

#### Returns

``null`` \| [`WebGL2RenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgl2renderingcontext)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16613

▸ **getContext**(`contextId`, `options?`): ``null`` \| [`OffscreenRenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreenrenderingcontext)

#### Parameters

| Name | Type |
| :------ | :------ |
| `contextId` | [`OffscreenRenderingContextId`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreenrenderingcontextid) |
| `options?` | `any` |

#### Returns

``null`` \| [`OffscreenRenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreenrenderingcontext)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16614

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`OffscreenCanvasEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvasEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`OffscreenCanvas`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#offscreencanvas), `ev`: [`OffscreenCanvasEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OffscreenCanvasEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16623

▸ **removeEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16624

___

### transferToImageBitmap

▸ **transferToImageBitmap**(): [`ImageBitmap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmap)

Returns a newly created ImageBitmap object with the image in the OffscreenCanvas object. The image in the OffscreenCanvas object is replaced with a new blank image.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/OffscreenCanvas/transferToImageBitmap)

#### Returns

[`ImageBitmap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmap)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16620
