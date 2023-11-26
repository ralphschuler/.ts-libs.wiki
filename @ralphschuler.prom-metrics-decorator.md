# Module: @ralphschuler/prom-metrics-decorator

## Table of contents

### Modules

- [\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E)

### Enumerations

- [TrackOption](../wiki/@ralphschuler.prom-metrics-decorator.TrackOption)

### Interfaces

- [IMetric](../wiki/@ralphschuler.prom-metrics-decorator.IMetric)
- [IMetricConfig](../wiki/@ralphschuler.prom-metrics-decorator.IMetricConfig)

### Type Aliases

- [MetricConfigurations](../wiki/@ralphschuler.prom-metrics-decorator#metricconfigurations)
- [MetricTypes](../wiki/@ralphschuler.prom-metrics-decorator#metrictypes)

### Functions

- [PromCounter](../wiki/@ralphschuler.prom-metrics-decorator#promcounter)
- [PromGauge](../wiki/@ralphschuler.prom-metrics-decorator#promgauge)
- [PromHistogram](../wiki/@ralphschuler.prom-metrics-decorator#promhistogram)
- [PromSummary](../wiki/@ralphschuler.prom-metrics-decorator#promsummary)

## Type Aliases

### MetricConfigurations

Ƭ **MetricConfigurations**: [`CounterConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.CounterConfiguration)\<`any`\> \| [`GaugeConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration)\<`any`\> \| [`HistogramConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration)\<`any`\> \| [`SummaryConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration)\<`any`\>

#### Defined in

[packages/prom-metrics-decorator/src/index.ts:21](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/prom-metrics-decorator/src/index.ts#L21)

___

### MetricTypes

Ƭ **MetricTypes**: [`Counter`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter) \| [`Gauge`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge) \| [`Histogram`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram) \| [`Summary`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary)\<`any`\>

#### Defined in

[packages/prom-metrics-decorator/src/index.ts:20](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/prom-metrics-decorator/src/index.ts#L20)

## Functions

### PromCounter

▸ **PromCounter**(`config`): (`target`: [`Object`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object) \| `Function`, `propertyKey?`: `string` \| `symbol`, `descriptor?`: [`PropertyDescriptor`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.PropertyDescriptor)) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`IMetricConfig`](../wiki/@ralphschuler.prom-metrics-decorator.IMetricConfig)\<[`CounterConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.CounterConfiguration)\<`any`\>\> |

#### Returns

`fn`

▸ (`target`, `propertyKey?`, `descriptor?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`Object`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object) \| `Function` |
| `propertyKey?` | `string` \| `symbol` |
| `descriptor?` | [`PropertyDescriptor`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.PropertyDescriptor) |

##### Returns

`void`

#### Defined in

[packages/prom-metrics-decorator/src/index.ts:61](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/prom-metrics-decorator/src/index.ts#L61)

___

### PromGauge

▸ **PromGauge**(`config`): (`target`: [`Object`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object) \| `Function`, `propertyKey?`: `string` \| `symbol`, `descriptor?`: [`PropertyDescriptor`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.PropertyDescriptor)) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`IMetricConfig`](../wiki/@ralphschuler.prom-metrics-decorator.IMetricConfig)\<[`GaugeConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration)\<`any`\>\> |

#### Returns

`fn`

▸ (`target`, `propertyKey?`, `descriptor?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`Object`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object) \| `Function` |
| `propertyKey?` | `string` \| `symbol` |
| `descriptor?` | [`PropertyDescriptor`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.PropertyDescriptor) |

##### Returns

`void`

#### Defined in

[packages/prom-metrics-decorator/src/index.ts:61](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/prom-metrics-decorator/src/index.ts#L61)

___

### PromHistogram

▸ **PromHistogram**(`config`): (`target`: [`Object`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object) \| `Function`, `propertyKey?`: `string` \| `symbol`, `descriptor?`: [`PropertyDescriptor`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.PropertyDescriptor)) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`IMetricConfig`](../wiki/@ralphschuler.prom-metrics-decorator.IMetricConfig)\<[`HistogramConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration)\<`any`\>\> |

#### Returns

`fn`

▸ (`target`, `propertyKey?`, `descriptor?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`Object`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object) \| `Function` |
| `propertyKey?` | `string` \| `symbol` |
| `descriptor?` | [`PropertyDescriptor`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.PropertyDescriptor) |

##### Returns

`void`

#### Defined in

[packages/prom-metrics-decorator/src/index.ts:61](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/prom-metrics-decorator/src/index.ts#L61)

___

### PromSummary

▸ **PromSummary**(`config`): (`target`: [`Object`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object) \| `Function`, `propertyKey?`: `string` \| `symbol`, `descriptor?`: [`PropertyDescriptor`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.PropertyDescriptor)) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`IMetricConfig`](../wiki/@ralphschuler.prom-metrics-decorator.IMetricConfig)\<[`SummaryConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration)\<`any`\>\> |

#### Returns

`fn`

▸ (`target`, `propertyKey?`, `descriptor?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`Object`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object) \| `Function` |
| `propertyKey?` | `string` \| `symbol` |
| `descriptor?` | [`PropertyDescriptor`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.PropertyDescriptor) |

##### Returns

`void`

#### Defined in

[packages/prom-metrics-decorator/src/index.ts:61](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/prom-metrics-decorator/src/index.ts#L61)
