# Interface: RTCDtlsTransport

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).RTCDtlsTransport

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDtlsTransport)

## Hierarchy

- `EventTarget`

  ↳ **`RTCDtlsTransport`**

## Table of contents

### Properties

- [iceTransport](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransport#icetransport)
- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransport#onerror)
- [onstatechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransport#onstatechange)
- [state](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransport#state)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransport#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransport#dispatchevent)
- [getRemoteCertificates](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransport#getremotecertificates)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransport#removeeventlistener)

## Properties

### iceTransport

• `Readonly` **iceTransport**: [`RTCIceTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcicetransport)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDtlsTransport/iceTransport)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17919

___

### onerror

• **onerror**: ``null`` \| (`this`: [`RTCDtlsTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtlstransport), `ev`: `Event`) => `any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17920

___

### onstatechange

• **onstatechange**: ``null`` \| (`this`: [`RTCDtlsTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtlstransport), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDtlsTransport/statechange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17922

___

### state

• `Readonly` **state**: [`RTCDtlsTransportState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtlstransportstate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDtlsTransport/state)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17924

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`RTCDtlsTransportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransportEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`RTCDtlsTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtlstransport), `ev`: [`RTCDtlsTransportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransportEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17927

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

node_modules/typescript/lib/lib.dom.d.ts:17928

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

### getRemoteCertificates

▸ **getRemoteCertificates**(): `ArrayBuffer`[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCDtlsTransport/getRemoteCertificates)

#### Returns

`ArrayBuffer`[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17926

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`RTCDtlsTransportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransportEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`RTCDtlsTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtlstransport), `ev`: [`RTCDtlsTransportEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCDtlsTransportEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17929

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

node_modules/typescript/lib/lib.dom.d.ts:17930
