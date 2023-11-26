# Interface: MediaStreamTrack

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MediaStreamTrack

A single media track within a stream; typically, these are audio or video tracks, but other track types may exist as well.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack)

## Hierarchy

- `EventTarget`

  ↳ **`MediaStreamTrack`**

## Table of contents

### Properties

- [contentHint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#contenthint)
- [enabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#enabled)
- [id](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#id)
- [kind](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#kind)
- [label](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#label)
- [muted](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#muted)
- [onended](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#onended)
- [onmute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#onmute)
- [onunmute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#onunmute)
- [readyState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#readystate)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#addeventlistener)
- [applyConstraints](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#applyconstraints)
- [clone](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#clone)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#dispatchevent)
- [getCapabilities](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#getcapabilities)
- [getConstraints](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#getconstraints)
- [getSettings](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#getsettings)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#removeeventlistener)
- [stop](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrack#stop)

## Properties

### contentHint

• **contentHint**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/contentHint)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15327

___

### enabled

• **enabled**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/enabled)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15329

___

### id

• `Readonly` **id**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/id)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15331

___

### kind

• `Readonly` **kind**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/kind)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15333

___

### label

• `Readonly` **label**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/label)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15335

___

### muted

• `Readonly` **muted**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/muted)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15337

___

### onended

• **onended**: ``null`` \| (`this`: [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/ended_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15339

___

### onmute

• **onmute**: ``null`` \| (`this`: [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/mute_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15341

___

### onunmute

• **onunmute**: ``null`` \| (`this`: [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/unmute_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15343

___

### readyState

• `Readonly` **readyState**: [`MediaStreamTrackState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrackstate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/readyState)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15345

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MediaStreamTrackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrackEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack), `ev`: [`MediaStreamTrackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrackEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15358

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

node_modules/typescript/lib/lib.dom.d.ts:15359

___

### applyConstraints

▸ **applyConstraints**(`constraints?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/applyConstraints)

#### Parameters

| Name | Type |
| :------ | :------ |
| `constraints?` | [`MediaTrackConstraints`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaTrackConstraints) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15347

___

### clone

▸ **clone**(): [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/clone)

#### Returns

[`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15349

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

### getCapabilities

▸ **getCapabilities**(): [`MediaTrackCapabilities`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaTrackCapabilities)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/getCapabilities)

#### Returns

[`MediaTrackCapabilities`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaTrackCapabilities)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15351

___

### getConstraints

▸ **getConstraints**(): [`MediaTrackConstraints`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaTrackConstraints)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/getConstraints)

#### Returns

[`MediaTrackConstraints`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaTrackConstraints)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15353

___

### getSettings

▸ **getSettings**(): [`MediaTrackSettings`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaTrackSettings)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/getSettings)

#### Returns

[`MediaTrackSettings`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaTrackSettings)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15355

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MediaStreamTrackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrackEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack), `ev`: [`MediaStreamTrackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamTrackEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15360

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

node_modules/typescript/lib/lib.dom.d.ts:15361

___

### stop

▸ **stop**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaStreamTrack/stop)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15357
