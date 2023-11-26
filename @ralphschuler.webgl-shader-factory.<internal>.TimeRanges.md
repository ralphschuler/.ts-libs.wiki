# Interface: TimeRanges

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).TimeRanges

Used to represent a set of time ranges, primarily for the purpose of tracking which portions of media have been buffered when loading it for use by the <audio> and <video> elements.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TimeRanges)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TimeRanges#length)

### Methods

- [end](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TimeRanges#end)
- [start](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.TimeRanges#start)

## Properties

### length

• `Readonly` **length**: `number`

Returns the number of ranges in the object.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TimeRanges/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22276

## Methods

### end

▸ **end**(`index`): `number`

Returns the time for the end of the range with the given index.

Throws an "IndexSizeError" DOMException if the index is out of range.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TimeRanges/end)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22284

___

### start

▸ **start**(`index`): `number`

Returns the time for the start of the range with the given index.

Throws an "IndexSizeError" DOMException if the index is out of range.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TimeRanges/start)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22292
