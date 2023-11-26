# Interface: RTCIceTransport

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).RTCIceTransport

Provides access to information about the ICE transport layer over which the data is being sent and received.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCIceTransport)

## Hierarchy

- `EventTarget`

  ↳ **`RTCIceTransport`**

## Table of contents

### Properties

- [gatheringState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransport#gatheringstate)
- [ongatheringstatechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransport#ongatheringstatechange)
- [onselectedcandidatepairchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransport#onselectedcandidatepairchange)
- [onstatechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransport#onstatechange)
- [state](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransport#state)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransport#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransport#dispatchevent)
- [getSelectedCandidatePair](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransport#getselectedcandidatepair)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransport#removeeventlistener)

## Properties

### gatheringState

• `Readonly` **gatheringState**: [`RTCIceGathererState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcicegathererstate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCIceTransport/gatheringState)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18047

___

### ongatheringstatechange

• **ongatheringstatechange**: ``null`` \| (`this`: [`RTCIceTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcicetransport), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCIceTransport/gatheringstatechange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18049

___

### onselectedcandidatepairchange

• **onselectedcandidatepairchange**: ``null`` \| (`this`: [`RTCIceTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcicetransport), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCIceTransport/selectedcandidatepairchange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18051

___

### onstatechange

• **onstatechange**: ``null`` \| (`this`: [`RTCIceTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcicetransport), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCIceTransport/statechange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18053

___

### state

• `Readonly` **state**: [`RTCIceTransportState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcicetransportstate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCIceTransport/state)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18055

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`RTCIceTransportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransportEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`RTCIceTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcicetransport), `ev`: [`RTCIceTransportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransportEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18058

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

node_modules/typescript/lib/lib.dom.d.ts:18059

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

### getSelectedCandidatePair

▸ **getSelectedCandidatePair**(): ``null`` \| [`RTCIceCandidatePair`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceCandidatePair)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCIceTransport/getSelectedCandidatePair)

#### Returns

``null`` \| [`RTCIceCandidatePair`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceCandidatePair)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18057

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`RTCIceTransportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransportEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`RTCIceTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcicetransport), `ev`: [`RTCIceTransportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCIceTransportEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18060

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

node_modules/typescript/lib/lib.dom.d.ts:18061
