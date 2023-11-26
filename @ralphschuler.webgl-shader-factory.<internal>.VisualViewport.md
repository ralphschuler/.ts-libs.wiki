# Interface: VisualViewport

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).VisualViewport

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport)

## Hierarchy

- `EventTarget`

  ↳ **`VisualViewport`**

## Table of contents

### Properties

- [height](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#height)
- [offsetLeft](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#offsetleft)
- [offsetTop](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#offsettop)
- [onresize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#onresize)
- [onscroll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#onscroll)
- [pageLeft](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#pageleft)
- [pageTop](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#pagetop)
- [scale](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#scale)
- [width](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#width)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewport#removeeventlistener)

## Properties

### height

• `Readonly` **height**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport/height)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22898

___

### offsetLeft

• `Readonly` **offsetLeft**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport/offsetLeft)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22900

___

### offsetTop

• `Readonly` **offsetTop**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport/offsetTop)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22902

___

### onresize

• **onresize**: ``null`` \| (`this`: [`VisualViewport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#visualviewport), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport/resize_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22904

___

### onscroll

• **onscroll**: ``null`` \| (`this`: [`VisualViewport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#visualviewport), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport/scroll_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22906

___

### pageLeft

• `Readonly` **pageLeft**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport/pageLeft)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22908

___

### pageTop

• `Readonly` **pageTop**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport/pageTop)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22910

___

### scale

• `Readonly` **scale**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport/scale)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22912

___

### width

• `Readonly` **width**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/VisualViewport/width)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22914

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`VisualViewportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewportEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`VisualViewport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#visualviewport), `ev`: [`VisualViewportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewportEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22915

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

node_modules/typescript/lib/lib.dom.d.ts:22916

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

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`VisualViewportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewportEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`VisualViewport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#visualviewport), `ev`: [`VisualViewportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VisualViewportEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22917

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

node_modules/typescript/lib/lib.dom.d.ts:22918
