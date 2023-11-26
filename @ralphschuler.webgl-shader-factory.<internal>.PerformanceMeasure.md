# Interface: PerformanceMeasure

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).PerformanceMeasure

PerformanceMeasure is an abstract interface for PerformanceEntry objects with an entryType of "measure". Entries of this type are created by calling performance.measure() to add a named DOMHighResTimeStamp (the measure) between two marks to the browser's performance timeline.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PerformanceMeasure)

## Hierarchy

- [`PerformanceEntry`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performanceentry)

  ↳ **`PerformanceMeasure`**

## Table of contents

### Properties

- [detail](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMeasure#detail)
- [duration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMeasure#duration)
- [entryType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMeasure#entrytype)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMeasure#name)
- [startTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMeasure#starttime)

### Methods

- [toJSON](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMeasure#tojson)

## Properties

### detail

• `Readonly` **detail**: `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PerformanceMeasure/detail)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17065

___

### duration

• `Readonly` **duration**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PerformanceEntry/duration)

#### Inherited from

PerformanceEntry.duration

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17008

___

### entryType

• `Readonly` **entryType**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PerformanceEntry/entryType)

#### Inherited from

PerformanceEntry.entryType

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17010

___

### name

• `Readonly` **name**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PerformanceEntry/name)

#### Inherited from

PerformanceEntry.name

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17012

___

### startTime

• `Readonly` **startTime**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PerformanceEntry/startTime)

#### Inherited from

PerformanceEntry.startTime

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17014

## Methods

### toJSON

▸ **toJSON**(): `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PerformanceEntry/toJSON)

#### Returns

`any`

#### Inherited from

PerformanceEntry.toJSON

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17016
