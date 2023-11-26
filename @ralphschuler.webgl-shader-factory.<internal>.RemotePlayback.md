# Interface: RemotePlayback

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).RemotePlayback

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RemotePlayback)

## Hierarchy

- `EventTarget`

  ↳ **`RemotePlayback`**

## Table of contents

### Properties

- [onconnect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#onconnect)
- [onconnecting](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#onconnecting)
- [ondisconnect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#ondisconnect)
- [state](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#state)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#addeventlistener)
- [cancelWatchAvailability](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#cancelwatchavailability)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#dispatchevent)
- [prompt](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#prompt)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#removeeventlistener)
- [watchAvailability](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlayback#watchavailability)

## Properties

### onconnect

• **onconnect**: ``null`` \| (`this`: [`RemotePlayback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#remoteplayback), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RemotePlayback/connect_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18587

___

### onconnecting

• **onconnecting**: ``null`` \| (`this`: [`RemotePlayback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#remoteplayback), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RemotePlayback/connecting_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18589

___

### ondisconnect

• **ondisconnect**: ``null`` \| (`this`: [`RemotePlayback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#remoteplayback), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RemotePlayback/disconnect_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18591

___

### state

• `Readonly` **state**: [`RemotePlaybackState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#remoteplaybackstate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RemotePlayback/state)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18593

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`RemotePlaybackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlaybackEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`RemotePlayback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#remoteplayback), `ev`: [`RemotePlaybackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlaybackEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18600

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

node_modules/typescript/lib/lib.dom.d.ts:18601

___

### cancelWatchAvailability

▸ **cancelWatchAvailability**(`id?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RemotePlayback/cancelWatchAvailability)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id?` | `number` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18595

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

### prompt

▸ **prompt**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RemotePlayback/prompt)

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18597

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`RemotePlaybackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlaybackEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`RemotePlayback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#remoteplayback), `ev`: [`RemotePlaybackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlaybackEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18602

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

node_modules/typescript/lib/lib.dom.d.ts:18603

___

### watchAvailability

▸ **watchAvailability**(`callback`): `Promise`\<`number`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RemotePlayback/watchAvailability)

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | [`RemotePlaybackAvailabilityCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RemotePlaybackAvailabilityCallback) |

#### Returns

`Promise`\<`number`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18599
