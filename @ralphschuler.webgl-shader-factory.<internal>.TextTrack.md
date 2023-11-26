# Interface: TextTrack

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).TextTrack

This interface also inherits properties from EventTarget.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack)

## Hierarchy

- `EventTarget`

  ↳ **`TextTrack`**

## Table of contents

### Properties

- [activeCues](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#activecues)
- [cues](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#cues)
- [id](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#id)
- [inBandMetadataTrackDispatchType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#inbandmetadatatrackdispatchtype)
- [kind](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#kind)
- [label](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#label)
- [language](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#language)
- [mode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#mode)
- [oncuechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#oncuechange)

### Methods

- [addCue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#addcue)
- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#dispatchevent)
- [removeCue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#removecue)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrack#removeeventlistener)

## Properties

### activeCues

• `Readonly` **activeCues**: ``null`` \| [`TextTrackCueList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcuelist)

Returns the text track cues from the text track list of cues that are currently active (i.e. that start before the current playback position and end after it), as a TextTrackCueList object.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/activeCues)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22073

___

### cues

• `Readonly` **cues**: ``null`` \| [`TextTrackCueList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcuelist)

Returns the text track list of cues, as a TextTrackCueList object.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/cues)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22079

___

### id

• `Readonly` **id**: `string`

Returns the ID of the given track.

For in-band tracks, this is the ID that can be used with a fragment if the format supports media fragment syntax, and that can be used with the getTrackById() method.

For TextTrack objects corresponding to track elements, this is the ID of the track element.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/id)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22089

___

### inBandMetadataTrackDispatchType

• `Readonly` **inBandMetadataTrackDispatchType**: `string`

Returns the text track in-band metadata track dispatch type string.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/inBandMetadataTrackDispatchType)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22095

___

### kind

• `Readonly` **kind**: [`TextTrackKind`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackkind)

Returns the text track kind string.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/kind)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22101

___

### label

• `Readonly` **label**: `string`

Returns the text track label, if there is one, or the empty string otherwise (indicating that a custom label probably needs to be generated from the other attributes of the object if the object is exposed to the user).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/label)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22107

___

### language

• `Readonly` **language**: `string`

Returns the text track language string.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/language)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22113

___

### mode

• **mode**: [`TextTrackMode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackmode)

Returns the text track mode, represented by a string from the following list:

Can be set, to change the mode.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/mode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22121

___

### oncuechange

• **oncuechange**: ``null`` \| (`this`: [`TextTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrack), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/cuechange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22123

## Methods

### addCue

▸ **addCue**(`cue`): `void`

Adds the given cue to textTrack's text track list of cues.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/addCue)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cue` | [`TextTrackCue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcue) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22129

___

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"cuechange"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`TextTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrack), `ev`: [`TextTrackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22136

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

node_modules/typescript/lib/lib.dom.d.ts:22137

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

### removeCue

▸ **removeCue**(`cue`): `void`

Removes the given cue from textTrack's text track list of cues.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrack/removeCue)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cue` | [`TextTrackCue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcue) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22135

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"cuechange"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`TextTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrack), `ev`: [`TextTrackEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22138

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

node_modules/typescript/lib/lib.dom.d.ts:22139
