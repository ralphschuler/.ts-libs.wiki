# Interface: MediaSource

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MediaSource

This Media Source Extensions API interface represents a source of media data for an HTMLMediaElement object. A MediaSource object can be attached to a HTMLMediaElement to be played in the user agent.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource)

## Hierarchy

- `EventTarget`

  ↳ **`MediaSource`**

## Table of contents

### Properties

- [activeSourceBuffers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#activesourcebuffers)
- [duration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#duration)
- [onsourceclose](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#onsourceclose)
- [onsourceended](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#onsourceended)
- [onsourceopen](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#onsourceopen)
- [readyState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#readystate)
- [sourceBuffers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#sourcebuffers)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#addeventlistener)
- [addSourceBuffer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#addsourcebuffer)
- [clearLiveSeekableRange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#clearliveseekablerange)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#dispatchevent)
- [endOfStream](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#endofstream)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#removeeventlistener)
- [removeSourceBuffer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#removesourcebuffer)
- [setLiveSeekableRange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSource#setliveseekablerange)

## Properties

### activeSourceBuffers

• `Readonly` **activeSourceBuffers**: [`SourceBufferList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebufferlist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/activeSourceBuffers)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15206

___

### duration

• **duration**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/duration)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15208

___

### onsourceclose

• **onsourceclose**: ``null`` \| (`this`: [`MediaSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediasource), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/sourceclose_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15210

___

### onsourceended

• **onsourceended**: ``null`` \| (`this`: [`MediaSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediasource), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/sourceended_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15212

___

### onsourceopen

• **onsourceopen**: ``null`` \| (`this`: [`MediaSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediasource), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/sourceopen_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15214

___

### readyState

• `Readonly` **readyState**: [`ReadyState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readystate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/readyState)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15216

___

### sourceBuffers

• `Readonly` **sourceBuffers**: [`SourceBufferList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebufferlist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/sourceBuffers)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15218

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MediaSourceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSourceEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediasource), `ev`: [`MediaSourceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSourceEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15229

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

node_modules/typescript/lib/lib.dom.d.ts:15230

___

### addSourceBuffer

▸ **addSourceBuffer**(`type`): [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/addSourceBuffer)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |

#### Returns

[`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15220

___

### clearLiveSeekableRange

▸ **clearLiveSeekableRange**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/clearLiveSeekableRange)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15222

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

### endOfStream

▸ **endOfStream**(`error?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/endOfStream)

#### Parameters

| Name | Type |
| :------ | :------ |
| `error?` | [`EndOfStreamError`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#endofstreamerror) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15224

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MediaSourceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSourceEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediasource), `ev`: [`MediaSourceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaSourceEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15231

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

node_modules/typescript/lib/lib.dom.d.ts:15232

___

### removeSourceBuffer

▸ **removeSourceBuffer**(`sourceBuffer`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/removeSourceBuffer)

#### Parameters

| Name | Type |
| :------ | :------ |
| `sourceBuffer` | [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15226

___

### setLiveSeekableRange

▸ **setLiveSeekableRange**(`start`, `end`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaSource/setLiveSeekableRange)

#### Parameters

| Name | Type |
| :------ | :------ |
| `start` | `number` |
| `end` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15228
