# Interface: Animation

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Animation

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation)

## Hierarchy

- `EventTarget`

  ↳ **`Animation`**

## Table of contents

### Properties

- [currentTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#currenttime)
- [effect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#effect)
- [finished](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#finished)
- [id](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#id)
- [oncancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#oncancel)
- [onfinish](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#onfinish)
- [onremove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#onremove)
- [pending](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#pending)
- [playState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#playstate)
- [playbackRate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#playbackrate)
- [ready](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#ready)
- [replaceState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#replacestate)
- [startTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#starttime)
- [timeline](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#timeline)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#addeventlistener)
- [cancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#cancel)
- [commitStyles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#commitstyles)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#dispatchevent)
- [finish](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#finish)
- [pause](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#pause)
- [persist](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#persist)
- [play](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#play)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#removeeventlistener)
- [reverse](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#reverse)
- [updatePlaybackRate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animation#updateplaybackrate)

## Properties

### currentTime

• **currentTime**: ``null`` \| [`CSSNumberish`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumberish)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/currentTime)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2445

___

### effect

• **effect**: ``null`` \| [`AnimationEffect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationeffect)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/effect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2447

___

### finished

• `Readonly` **finished**: `Promise`\<[`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/finished)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2449

___

### id

• **id**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/id)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2451

___

### oncancel

• **oncancel**: ``null`` \| (`this`: [`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation), `ev`: [`AnimationPlaybackEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationplaybackevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/cancel_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2453

___

### onfinish

• **onfinish**: ``null`` \| (`this`: [`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation), `ev`: [`AnimationPlaybackEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationplaybackevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/finish_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2455

___

### onremove

• **onremove**: ``null`` \| (`this`: [`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/remove_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2457

___

### pending

• `Readonly` **pending**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/pending)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2459

___

### playState

• `Readonly` **playState**: [`AnimationPlayState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationplaystate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/playState)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2461

___

### playbackRate

• **playbackRate**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/playbackRate)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2463

___

### ready

• `Readonly` **ready**: `Promise`\<[`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/ready)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2465

___

### replaceState

• `Readonly` **replaceState**: [`AnimationReplaceState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationreplacestate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/replaceState)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2467

___

### startTime

• **startTime**: ``null`` \| [`CSSNumberish`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumberish)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/startTime)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2469

___

### timeline

• **timeline**: ``null`` \| [`AnimationTimeline`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationtimeline)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/timeline)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2471

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`AnimationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AnimationEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation), `ev`: [`AnimationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AnimationEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2488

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

node_modules/typescript/lib/lib.dom.d.ts:2489

___

### cancel

▸ **cancel**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/cancel)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2473

___

### commitStyles

▸ **commitStyles**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/commitStyles)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2475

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

### finish

▸ **finish**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/finish)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2477

___

### pause

▸ **pause**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/pause)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2479

___

### persist

▸ **persist**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/persist)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2481

___

### play

▸ **play**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/play)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2483

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`AnimationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AnimationEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation), `ev`: [`AnimationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AnimationEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2490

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

node_modules/typescript/lib/lib.dom.d.ts:2491

___

### reverse

▸ **reverse**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/reverse)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2485

___

### updatePlaybackRate

▸ **updatePlaybackRate**(`playbackRate`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Animation/updatePlaybackRate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `playbackRate` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2487
