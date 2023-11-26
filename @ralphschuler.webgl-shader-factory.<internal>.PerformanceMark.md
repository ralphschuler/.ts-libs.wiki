# Interface: PerformanceMark

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).PerformanceMark

PerformanceMark is an abstract interface for PerformanceEntry objects with an entryType of "mark". Entries of this type are created by calling performance.mark() to add a named DOMHighResTimeStamp (the mark) to the browser's performance timeline.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PerformanceMark)

## Hierarchy

- [`PerformanceEntry`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performanceentry)

  ↳ **`PerformanceMark`**

## Table of contents

### Properties

- [detail](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMark#detail)
- [duration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMark#duration)
- [entryType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMark#entrytype)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMark#name)
- [startTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMark#starttime)

### Methods

- [toJSON](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PerformanceMark#tojson)

## Properties

### detail

• `Readonly` **detail**: `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PerformanceMark/detail)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17050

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
