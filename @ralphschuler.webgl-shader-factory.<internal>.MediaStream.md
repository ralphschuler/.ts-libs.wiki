# Interface: MediaStream

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MediaStream

A stream of media content. A stream consists of several tracks such as video or audio tracks. Each track is specified as an instance of MediaStreamTrack.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream)

## Hierarchy

- `EventTarget`

  ↳ **`MediaStream`**

## Table of contents

### Properties

- [active](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#active)
- [id](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#id)
- [onaddtrack](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#onaddtrack)
- [onremovetrack](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#onremovetrack)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#addeventlistener)
- [addTrack](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#addtrack)
- [clone](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#clone)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#dispatchevent)
- [getAudioTracks](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#getaudiotracks)
- [getTrackById](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#gettrackbyid)
- [getTracks](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#gettracks)
- [getVideoTracks](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#getvideotracks)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#removeeventlistener)
- [removeTrack](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStream#removetrack)

## Properties

### active

• `Readonly` **active**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/active)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15254

___

### id

• `Readonly` **id**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/id)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15256

___

### onaddtrack

• **onaddtrack**: ``null`` \| (`this`: [`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream), `ev`: [`MediaStreamTrackEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrackevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/addtrack_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15258

___

### onremovetrack

• **onremovetrack**: ``null`` \| (`this`: [`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream), `ev`: [`MediaStreamTrackEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrackevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/removetrack_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15260

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MediaStreamEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream), `ev`: [`MediaStreamEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15275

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

node_modules/typescript/lib/lib.dom.d.ts:15276

___

### addTrack

▸ **addTrack**(`track`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/addTrack)

#### Parameters

| Name | Type |
| :------ | :------ |
| `track` | [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15262

___

### clone

▸ **clone**(): [`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/clone)

#### Returns

[`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15264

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

### getAudioTracks

▸ **getAudioTracks**(): [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/getAudioTracks)

#### Returns

[`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15266

___

### getTrackById

▸ **getTrackById**(`trackId`): ``null`` \| [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/getTrackById)

#### Parameters

| Name | Type |
| :------ | :------ |
| `trackId` | `string` |

#### Returns

``null`` \| [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15268

___

### getTracks

▸ **getTracks**(): [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/getTracks)

#### Returns

[`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15270

___

### getVideoTracks

▸ **getVideoTracks**(): [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/getVideoTracks)

#### Returns

[`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15272

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MediaStreamEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream), `ev`: [`MediaStreamEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15277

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

node_modules/typescript/lib/lib.dom.d.ts:15278

___

### removeTrack

▸ **removeTrack**(`track`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStream/removeTrack)

#### Parameters

| Name | Type |
| :------ | :------ |
| `track` | [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15274
