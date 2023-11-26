# Module: \<internal\>

## Table of contents

### Namespaces

- [Counter](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter)
- [Gauge](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge)
- [Histogram](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram)
- [Summary](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary)

### Enumerations

- [MetricType](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricType)

### Classes

- [Counter](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter)
- [Gauge](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge)
- [Histogram](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram)
- [Registry](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry)
- [Summary](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary)

### Interfaces

- [CounterConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.CounterConfiguration)
- [GaugeConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration)
- [HistogramConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration)
- [MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration)
- [MetricObject](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject)
- [MetricObjectWithValues](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)
- [Object](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Object)
- [PropertyDescriptor](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.PropertyDescriptor)
- [SummaryConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration)

### Type Aliases

- [Aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#aggregator)
- [CollectFunction](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#collectfunction)
- [LabelValues](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#labelvalues)
- [Metric](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metric)
- [MetricValue](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvalue)
- [MetricValueWithName](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvaluewithname)
- [Partial](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)
- [PropertyKey](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#propertykey)
- [Record](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)

### Functions

- [Object](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object)

## Type Aliases

### Aggregator

Ƭ **Aggregator**: ``"omit"`` \| ``"sum"`` \| ``"first"`` \| ``"min"`` \| ``"max"`` \| ``"average"``

Aggregation methods, used for aggregating metrics in a Node.js cluster.

#### Defined in

node_modules/prom-client/index.d.ts:128

___

### CollectFunction

Ƭ **CollectFunction**\<`T`\>: (`this`: `T`) => `void` \| `Promise`\<`void`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

▸ (`this`): `void` \| `Promise`\<`void`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `T` |

##### Returns

`void` \| `Promise`\<`void`\>

#### Defined in

node_modules/prom-client/index.d.ts:137

___

### LabelValues

Ƭ **LabelValues**\<`T`\>: [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Defined in

node_modules/prom-client/index.d.ts:161

___

### Metric

Ƭ **Metric**\<`T`\>: [`Counter`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter)\<`T`\> \| [`Gauge`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge)\<`T`\> \| [`Summary`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary)\<`T`\> \| [`Histogram`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram)\<`T`\>

General metric type

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` = `string` |

#### Defined in

node_modules/prom-client/index.d.ts:119

___

### MetricValue

Ƭ **MetricValue**\<`T`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `labels` | [`LabelValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#labelvalues)\<`T`\> |
| `value` | `number` |

#### Defined in

node_modules/prom-client/index.d.ts:152

___

### MetricValueWithName

Ƭ **MetricValueWithName**\<`T`\>: [`MetricValue`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvalue)\<`T`\> & \{ `metricName?`: `string`  }

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Defined in

node_modules/prom-client/index.d.ts:157

___

### Partial

Ƭ **Partial**\<`T`\>: \{ [P in keyof T]?: T[P] }

Make all properties in T optional

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1577

___

### PropertyKey

Ƭ **PropertyKey**: `string` \| `number` \| `symbol`

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:108

___

### Record

Ƭ **Record**\<`K`, `T`\>: \{ [P in K]: T }

Construct a type with a set of properties K of type T

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof `any` |
| `T` | `T` |

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1605

## Functions

### Object

▸ **Object**(): `any`

Provides functionality common to all JavaScript objects.

#### Returns

`any`

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:157

▸ **Object**(`value`): `any`

Provides functionality common to all JavaScript objects.

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `any` |

#### Returns

`any`

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:158
