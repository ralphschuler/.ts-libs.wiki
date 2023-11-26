# Interface: RTCDTMFSender

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).RTCDTMFSender

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDTMFSender)

## Hierarchy

- `EventTarget`

  ↳ **`RTCDTMFSender`**

## Table of contents

### Properties

- [canInsertDTMF](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDTMFSender#caninsertdtmf)
- [ontonechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDTMFSender#ontonechange)
- [toneBuffer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDTMFSender#tonebuffer)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDTMFSender#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDTMFSender#dispatchevent)
- [insertDTMF](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDTMFSender#insertdtmf)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDTMFSender#removeeventlistener)

## Properties

### canInsertDTMF

• `Readonly` **canInsertDTMF**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDTMFSender/canInsertDTMF)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17804

___

### ontonechange

• **ontonechange**: ``null`` \| (`this`: [`RTCDTMFSender`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtmfsender), `ev`: [`RTCDTMFToneChangeEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtmftonechangeevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDTMFSender/tonechange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17806

___

### toneBuffer

• `Readonly` **toneBuffer**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDTMFSender/toneBuffer)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17808

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"tonechange"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`RTCDTMFSender`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtmfsender), `ev`: [`RTCDTMFSenderEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDTMFSenderEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17811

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

node_modules/typescript/lib/lib.dom.d.ts:17812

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

### insertDTMF

▸ **insertDTMF**(`tones`, `duration?`, `interToneGap?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDTMFSender/insertDTMF)

#### Parameters

| Name | Type |
| :------ | :------ |
| `tones` | `string` |
| `duration?` | `number` |
| `interToneGap?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17810

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"tonechange"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`RTCDTMFSender`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtmfsender), `ev`: [`RTCDTMFSenderEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDTMFSenderEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17813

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

node_modules/typescript/lib/lib.dom.d.ts:17814
