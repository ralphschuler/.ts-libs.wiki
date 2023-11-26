# Interface: Performance

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Performance

Provides access to performance-related information for the current page. It's part of the High Resolution Time API, but is enhanced by the Performance Timeline API, the Navigation Timing API, the User Timing API, and the Resource Timing API.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance)

## Hierarchy

- `EventTarget`

  ↳ **`Performance`**

## Table of contents

### Properties

- [eventCounts](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#eventcounts)
- [navigation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#navigation)
- [onresourcetimingbufferfull](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#onresourcetimingbufferfull)
- [timeOrigin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#timeorigin)
- [timing](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#timing)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#addeventlistener)
- [clearMarks](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#clearmarks)
- [clearMeasures](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#clearmeasures)
- [clearResourceTimings](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#clearresourcetimings)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#dispatchevent)
- [getEntries](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#getentries)
- [getEntriesByName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#getentriesbyname)
- [getEntriesByType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#getentriesbytype)
- [mark](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#mark)
- [measure](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#measure)
- [now](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#now)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#removeeventlistener)
- [setResourceTimingBufferSize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#setresourcetimingbuffersize)
- [toJSON](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Performance#tojson)

## Properties

### eventCounts

• `Readonly` **eventCounts**: [`EventCounts`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventcounts)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/eventCounts)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16951

___

### navigation

• `Readonly` **navigation**: [`PerformanceNavigation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performancenavigation)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/navigation)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16957

___

### onresourcetimingbufferfull

• **onresourcetimingbufferfull**: ``null`` \| (`this`: [`Performance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performance), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/resourcetimingbufferfull_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16959

___

### timeOrigin

• `Readonly` **timeOrigin**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/timeOrigin)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16961

___

### timing

• `Readonly` **timing**: [`PerformanceTiming`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performancetiming)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/timing)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16967

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"resourcetimingbufferfull"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`Performance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performance), `ev`: [`PerformanceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16990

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

node_modules/typescript/lib/lib.dom.d.ts:16991

___

### clearMarks

▸ **clearMarks**(`markName?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/clearMarks)

#### Parameters

| Name | Type |
| :------ | :------ |
| `markName?` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16969

___

### clearMeasures

▸ **clearMeasures**(`measureName?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/clearMeasures)

#### Parameters

| Name | Type |
| :------ | :------ |
| `measureName?` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16971

___

### clearResourceTimings

▸ **clearResourceTimings**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/clearResourceTimings)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16973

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

### getEntries

▸ **getEntries**(): [`PerformanceEntryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performanceentrylist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/getEntries)

#### Returns

[`PerformanceEntryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performanceentrylist)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16975

___

### getEntriesByName

▸ **getEntriesByName**(`name`, `type?`): [`PerformanceEntryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performanceentrylist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/getEntriesByName)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `type?` | `string` |

#### Returns

[`PerformanceEntryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performanceentrylist)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16977

___

### getEntriesByType

▸ **getEntriesByType**(`type`): [`PerformanceEntryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performanceentrylist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/getEntriesByType)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |

#### Returns

[`PerformanceEntryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performanceentrylist)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16979

___

### mark

▸ **mark**(`markName`, `markOptions?`): [`PerformanceMark`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performancemark)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/mark)

#### Parameters

| Name | Type |
| :------ | :------ |
| `markName` | `string` |
| `markOptions?` | [`PerformanceMarkOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMarkOptions) |

#### Returns

[`PerformanceMark`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performancemark)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16981

___

### measure

▸ **measure**(`measureName`, `startOrMeasureOptions?`, `endMark?`): [`PerformanceMeasure`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performancemeasure)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/measure)

#### Parameters

| Name | Type |
| :------ | :------ |
| `measureName` | `string` |
| `startOrMeasureOptions?` | `string` \| [`PerformanceMeasureOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMeasureOptions) |
| `endMark?` | `string` |

#### Returns

[`PerformanceMeasure`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performancemeasure)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16983

___

### now

▸ **now**(): `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/now)

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16985

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"resourcetimingbufferfull"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`Performance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performance), `ev`: [`PerformanceEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16992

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

node_modules/typescript/lib/lib.dom.d.ts:16993

___

### setResourceTimingBufferSize

▸ **setResourceTimingBufferSize**(`maxSize`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/setResourceTimingBufferSize)

#### Parameters

| Name | Type |
| :------ | :------ |
| `maxSize` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16987

___

### toJSON

▸ **toJSON**(): `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Performance/toJSON)

#### Returns

`any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16989
