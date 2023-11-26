# Interface: MediaDevices

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MediaDevices

Provides access to connected media input devices like cameras and microphones, as well as screen sharing. In essence, it lets you obtain access to any hardware source of media data.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaDevices)

## Hierarchy

- `EventTarget`

  ↳ **`MediaDevices`**

## Table of contents

### Properties

- [ondevicechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevices#ondevicechange)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevices#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevices#dispatchevent)
- [enumerateDevices](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevices#enumeratedevices)
- [getDisplayMedia](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevices#getdisplaymedia)
- [getSupportedConstraints](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevices#getsupportedconstraints)
- [getUserMedia](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevices#getusermedia)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevices#removeeventlistener)

## Properties

### ondevicechange

• **ondevicechange**: ``null`` \| (`this`: [`MediaDevices`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediadevices), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaDevices/devicechange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14835

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"devicechange"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaDevices`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediadevices), `ev`: [`MediaDevicesEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevicesEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14844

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

node_modules/typescript/lib/lib.dom.d.ts:14845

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

### enumerateDevices

▸ **enumerateDevices**(): `Promise`\<[`MediaDeviceInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediadeviceinfo)[]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaDevices/enumerateDevices)

#### Returns

`Promise`\<[`MediaDeviceInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediadeviceinfo)[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14837

___

### getDisplayMedia

▸ **getDisplayMedia**(`options?`): `Promise`\<[`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaDevices/getDisplayMedia)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`DisplayMediaStreamOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DisplayMediaStreamOptions) |

#### Returns

`Promise`\<[`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14839

___

### getSupportedConstraints

▸ **getSupportedConstraints**(): [`MediaTrackSupportedConstraints`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaTrackSupportedConstraints)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaDevices/getSupportedConstraints)

#### Returns

[`MediaTrackSupportedConstraints`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaTrackSupportedConstraints)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14841

___

### getUserMedia

▸ **getUserMedia**(`constraints?`): `Promise`\<[`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaDevices/getUserMedia)

#### Parameters

| Name | Type |
| :------ | :------ |
| `constraints?` | [`MediaStreamConstraints`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaStreamConstraints) |

#### Returns

`Promise`\<[`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14843

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"devicechange"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaDevices`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediadevices), `ev`: [`MediaDevicesEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaDevicesEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14846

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

node_modules/typescript/lib/lib.dom.d.ts:14847
