# Interface: SpeechSynthesisUtterance

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SpeechSynthesisUtterance

This Web Speech API interface represents a speech request. It contains the content the speech service should read and information about how to read it (e.g. language, pitch and volume.)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance)

## Hierarchy

- `EventTarget`

  ↳ **`SpeechSynthesisUtterance`**

## Table of contents

### Properties

- [lang](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#lang)
- [onboundary](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#onboundary)
- [onend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#onend)
- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#onerror)
- [onmark](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#onmark)
- [onpause](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#onpause)
- [onresume](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#onresume)
- [onstart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#onstart)
- [pitch](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#pitch)
- [rate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#rate)
- [text](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#text)
- [voice](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#voice)
- [volume](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#volume)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtterance#removeeventlistener)

## Properties

### lang

• **lang**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/lang)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21516

___

### onboundary

• **onboundary**: ``null`` \| (`this`: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance), `ev`: [`SpeechSynthesisEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/boundary_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21518

___

### onend

• **onend**: ``null`` \| (`this`: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance), `ev`: [`SpeechSynthesisEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/end_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21520

___

### onerror

• **onerror**: ``null`` \| (`this`: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance), `ev`: [`SpeechSynthesisErrorEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesiserrorevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/error_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21522

___

### onmark

• **onmark**: ``null`` \| (`this`: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance), `ev`: [`SpeechSynthesisEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/mark_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21524

___

### onpause

• **onpause**: ``null`` \| (`this`: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance), `ev`: [`SpeechSynthesisEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/pause_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21526

___

### onresume

• **onresume**: ``null`` \| (`this`: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance), `ev`: [`SpeechSynthesisEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/resume_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21528

___

### onstart

• **onstart**: ``null`` \| (`this`: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance), `ev`: [`SpeechSynthesisEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/start_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21530

___

### pitch

• **pitch**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/pitch)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21532

___

### rate

• **rate**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/rate)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21534

___

### text

• **text**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/text)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21536

___

### voice

• **voice**: ``null`` \| [`SpeechSynthesisVoice`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisvoice)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/voice)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21538

___

### volume

• **volume**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisUtterance/volume)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21540

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SpeechSynthesisUtteranceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtteranceEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance), `ev`: [`SpeechSynthesisUtteranceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtteranceEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21541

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

node_modules/typescript/lib/lib.dom.d.ts:21542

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
| `K` | extends keyof [`SpeechSynthesisUtteranceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtteranceEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance), `ev`: [`SpeechSynthesisUtteranceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisUtteranceEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21543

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

node_modules/typescript/lib/lib.dom.d.ts:21544
