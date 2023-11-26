# Interface: SourceBuffer

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SourceBuffer

A chunk of media to be passed into an HTMLMediaElement and played, via a MediaSource object. This can be made up of one or several media segments.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer)

## Hierarchy

- `EventTarget`

  ↳ **`SourceBuffer`**

## Table of contents

### Properties

- [appendWindowEnd](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#appendwindowend)
- [appendWindowStart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#appendwindowstart)
- [buffered](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#buffered)
- [mode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#mode)
- [onabort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#onabort)
- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#onerror)
- [onupdate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#onupdate)
- [onupdateend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#onupdateend)
- [onupdatestart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#onupdatestart)
- [timestampOffset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#timestampoffset)
- [updating](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#updating)

### Methods

- [abort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#abort)
- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#addeventlistener)
- [appendBuffer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#appendbuffer)
- [changeType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#changetype)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#dispatchevent)
- [remove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#remove)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBuffer#removeeventlistener)

## Properties

### appendWindowEnd

• **appendWindowEnd**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/appendWindowEnd)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21314

___

### appendWindowStart

• **appendWindowStart**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/appendWindowStart)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21316

___

### buffered

• `Readonly` **buffered**: [`TimeRanges`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#timeranges)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/buffered)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21318

___

### mode

• **mode**: [`AppendMode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#appendmode)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/mode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21320

___

### onabort

• **onabort**: ``null`` \| (`this`: [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/abort_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21322

___

### onerror

• **onerror**: ``null`` \| (`this`: [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/error_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21324

___

### onupdate

• **onupdate**: ``null`` \| (`this`: [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/update_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21326

___

### onupdateend

• **onupdateend**: ``null`` \| (`this`: [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/updateend_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21328

___

### onupdatestart

• **onupdatestart**: ``null`` \| (`this`: [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/updatestart_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21330

___

### timestampOffset

• **timestampOffset**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/timestampOffset)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21332

___

### updating

• `Readonly` **updating**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/updating)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21334

## Methods

### abort

▸ **abort**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/abort)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21336

___

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SourceBufferEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer), `ev`: [`SourceBufferEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21343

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

node_modules/typescript/lib/lib.dom.d.ts:21344

___

### appendBuffer

▸ **appendBuffer**(`data`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/appendBuffer)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21338

___

### changeType

▸ **changeType**(`type`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/changeType)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21340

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

### remove

▸ **remove**(`start`, `end`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBuffer/remove)

#### Parameters

| Name | Type |
| :------ | :------ |
| `start` | `number` |
| `end` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21342

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SourceBufferEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer), `ev`: [`SourceBufferEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21345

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

node_modules/typescript/lib/lib.dom.d.ts:21346
