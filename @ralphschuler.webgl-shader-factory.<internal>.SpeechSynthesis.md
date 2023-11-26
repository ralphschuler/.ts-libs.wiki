# Interface: SpeechSynthesis

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SpeechSynthesis

This Web Speech API interface is the controller interface for the speech service; this can be used to retrieve information about the synthesis voices available on the device, start and pause speech, and other commands besides.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis)

## Hierarchy

- `EventTarget`

  ↳ **`SpeechSynthesis`**

## Table of contents

### Properties

- [onvoiceschanged](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#onvoiceschanged)
- [paused](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#paused)
- [pending](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#pending)
- [speaking](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#speaking)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#addeventlistener)
- [cancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#cancel)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#dispatchevent)
- [getVoices](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#getvoices)
- [pause](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#pause)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#removeeventlistener)
- [resume](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#resume)
- [speak](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesis#speak)

## Properties

### onvoiceschanged

• **onvoiceschanged**: ``null`` \| (`this`: [`SpeechSynthesis`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesis), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis/voiceschanged_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21437

___

### paused

• `Readonly` **paused**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis/paused)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21439

___

### pending

• `Readonly` **pending**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis/pending)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21441

___

### speaking

• `Readonly` **speaking**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis/speaking)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21443

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"voiceschanged"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SpeechSynthesis`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesis), `ev`: [`SpeechSynthesisEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21454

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

node_modules/typescript/lib/lib.dom.d.ts:21455

___

### cancel

▸ **cancel**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis/cancel)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21445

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

### getVoices

▸ **getVoices**(): [`SpeechSynthesisVoice`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisvoice)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis/getVoices)

#### Returns

[`SpeechSynthesisVoice`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisvoice)[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21447

___

### pause

▸ **pause**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis/pause)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21449

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"voiceschanged"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SpeechSynthesis`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesis), `ev`: [`SpeechSynthesisEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21456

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

node_modules/typescript/lib/lib.dom.d.ts:21457

___

### resume

▸ **resume**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis/resume)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21451

___

### speak

▸ **speak**(`utterance`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesis/speak)

#### Parameters

| Name | Type |
| :------ | :------ |
| `utterance` | [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21453
