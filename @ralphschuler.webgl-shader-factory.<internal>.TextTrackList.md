# Interface: TextTrackList

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).TextTrackList

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackList)

## Hierarchy

- `EventTarget`

  ↳ **`TextTrackList`**

## Indexable

▪ [index: `number`]: [`TextTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrack)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackList#length)
- [onaddtrack](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackList#onaddtrack)
- [onchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackList#onchange)
- [onremovetrack](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackList#onremovetrack)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackList#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackList#dispatchevent)
- [getTrackById](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackList#gettrackbyid)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackList#removeeventlistener)

## Properties

### length

• `Readonly` **length**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackList/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22244

___

### onaddtrack

• **onaddtrack**: ``null`` \| (`this`: [`TextTrackList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttracklist), `ev`: [`TrackEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#trackevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackList/addtrack_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22246

___

### onchange

• **onchange**: ``null`` \| (`this`: [`TextTrackList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttracklist), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackList/change_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22248

___

### onremovetrack

• **onremovetrack**: ``null`` \| (`this`: [`TextTrackList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttracklist), `ev`: [`TrackEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#trackevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackList/removetrack_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22250

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`TextTrackListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackListEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`TextTrackList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttracklist), `ev`: [`TextTrackListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackListEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22253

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

node_modules/typescript/lib/lib.dom.d.ts:22254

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

### getTrackById

▸ **getTrackById**(`id`): ``null`` \| [`TextTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrack)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackList/getTrackById)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

``null`` \| [`TextTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrack)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22252

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`TextTrackListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackListEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`TextTrackList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttracklist), `ev`: [`TextTrackListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackListEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22255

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

node_modules/typescript/lib/lib.dom.d.ts:22256
