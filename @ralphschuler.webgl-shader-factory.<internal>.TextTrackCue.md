# Interface: TextTrackCue

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).TextTrackCue

TextTrackCues represent a string of text that will be displayed for some duration of time on a TextTrack. This includes the start and end times that the cue will be displayed. A TextTrackCue cannot be used directly, instead one of the derived types (e.g. VTTCue) must be used.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCue)

## Hierarchy

- `EventTarget`

  ↳ **`TextTrackCue`**

## Table of contents

### Properties

- [endTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#endtime)
- [id](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#id)
- [onenter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#onenter)
- [onexit](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#onexit)
- [pauseOnExit](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#pauseonexit)
- [startTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#starttime)
- [track](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#track)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCue#removeeventlistener)

## Properties

### endTime

• **endTime**: `number`

Returns the text track cue end time, in seconds.

Can be set.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCue/endTime)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22165

___

### id

• **id**: `string`

Returns the text track cue identifier.

Can be set.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCue/id)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22173

___

### onenter

• **onenter**: ``null`` \| (`this`: [`TextTrackCue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcue), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCue/enter_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22175

___

### onexit

• **onexit**: ``null`` \| (`this`: [`TextTrackCue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcue), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCue/exit_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22177

___

### pauseOnExit

• **pauseOnExit**: `boolean`

Returns true if the text track cue pause-on-exit flag is set, false otherwise.

Can be set.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCue/pauseOnExit)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22185

___

### startTime

• **startTime**: `number`

Returns the text track cue start time, in seconds.

Can be set.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCue/startTime)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22193

___

### track

• `Readonly` **track**: ``null`` \| [`TextTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrack)

Returns the TextTrack object to which this text track cue belongs, if any, or null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCue/track)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22199

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`TextTrackCueEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCueEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`TextTrackCue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcue), `ev`: [`TextTrackCueEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCueEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22200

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

node_modules/typescript/lib/lib.dom.d.ts:22201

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
| `K` | extends keyof [`TextTrackCueEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCueEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`TextTrackCue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcue), `ev`: [`TextTrackCueEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCueEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22202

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

node_modules/typescript/lib/lib.dom.d.ts:22203
