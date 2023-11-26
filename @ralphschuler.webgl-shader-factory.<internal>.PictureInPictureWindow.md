# Interface: PictureInPictureWindow

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).PictureInPictureWindow

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PictureInPictureWindow)

## Hierarchy

- `EventTarget`

  ↳ **`PictureInPictureWindow`**

## Table of contents

### Properties

- [height](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PictureInPictureWindow#height)
- [onresize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PictureInPictureWindow#onresize)
- [width](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PictureInPictureWindow#width)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PictureInPictureWindow#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PictureInPictureWindow#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PictureInPictureWindow#removeeventlistener)

## Properties

### height

• `Readonly` **height**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PictureInPictureWindow/height)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17470

___

### onresize

• **onresize**: ``null`` \| (`this`: [`PictureInPictureWindow`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pictureinpicturewindow), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PictureInPictureWindow/resize_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17472

___

### width

• `Readonly` **width**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PictureInPictureWindow/width)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17474

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"resize"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`PictureInPictureWindow`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pictureinpicturewindow), `ev`: [`PictureInPictureWindowEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PictureInPictureWindowEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17475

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

node_modules/typescript/lib/lib.dom.d.ts:17476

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
| `K` | extends ``"resize"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`PictureInPictureWindow`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pictureinpicturewindow), `ev`: [`PictureInPictureWindowEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PictureInPictureWindowEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17477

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

node_modules/typescript/lib/lib.dom.d.ts:17478
