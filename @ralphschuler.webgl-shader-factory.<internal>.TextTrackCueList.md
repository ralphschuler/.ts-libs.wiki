# Interface: TextTrackCueList

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).TextTrackCueList

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCueList)

## Indexable

▪ [index: `number`]: [`TextTrackCue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcue)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCueList#length)

### Methods

- [getCueById](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TextTrackCueList#getcuebyid)

## Properties

### length

• `Readonly` **length**: `number`

Returns the number of cues in the list.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCueList/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22218

## Methods

### getCueById

▸ **getCueById**(`id`): ``null`` \| [`TextTrackCue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcue)

Returns the first text track cue (in text track cue order) with text track cue identifier id.

Returns null if none of the cues have the given identifier or if the argument is the empty string.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TextTrackCueList/getCueById)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

``null`` \| [`TextTrackCue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#texttrackcue)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22226
