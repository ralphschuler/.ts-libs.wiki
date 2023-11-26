# Module: @ralphschuler/prom-metrics-decorator

## Table of contents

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

Ƭ **MetricConfigurations**: `CounterConfiguration`\<`any`\> \| `GaugeConfiguration`\<`any`\> \| `HistogramConfiguration`\<`any`\> \| `SummaryConfiguration`\<`any`\>

#### Defined in

[index.ts:21](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/prom-metrics-decorator/src/index.ts#L21)

___

### MetricTypes

Ƭ **MetricTypes**: `Counter` \| `Gauge` \| `Histogram` \| `Summary`\<`any`\>

#### Defined in

[index.ts:20](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/prom-metrics-decorator/src/index.ts#L20)

## Functions

### PromCounter

▸ **PromCounter**(`config`): (`target`: `Object` \| `Function`, `propertyKey?`: `string` \| `symbol`, `descriptor?`: `PropertyDescriptor`) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`IMetricConfig`](../wiki/@ralphschuler.prom-metrics-decorator.IMetricConfig)\<`CounterConfiguration`\<`any`\>\> |

#### Returns

`fn`

▸ (`target`, `propertyKey?`, `descriptor?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `Object` \| `Function` |
| `propertyKey?` | `string` \| `symbol` |
| `descriptor?` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[index.ts:61](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/prom-metrics-decorator/src/index.ts#L61)

___

### PromGauge

▸ **PromGauge**(`config`): (`target`: `Object` \| `Function`, `propertyKey?`: `string` \| `symbol`, `descriptor?`: `PropertyDescriptor`) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`IMetricConfig`](../wiki/@ralphschuler.prom-metrics-decorator.IMetricConfig)\<`GaugeConfiguration`\<`any`\>\> |

#### Returns

`fn`

▸ (`target`, `propertyKey?`, `descriptor?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `Object` \| `Function` |
| `propertyKey?` | `string` \| `symbol` |
| `descriptor?` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[index.ts:61](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/prom-metrics-decorator/src/index.ts#L61)

___

### PromHistogram

▸ **PromHistogram**(`config`): (`target`: `Object` \| `Function`, `propertyKey?`: `string` \| `symbol`, `descriptor?`: `PropertyDescriptor`) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`IMetricConfig`](../wiki/@ralphschuler.prom-metrics-decorator.IMetricConfig)\<`HistogramConfiguration`\<`any`\>\> |

#### Returns

`fn`

▸ (`target`, `propertyKey?`, `descriptor?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `Object` \| `Function` |
| `propertyKey?` | `string` \| `symbol` |
| `descriptor?` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[index.ts:61](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/prom-metrics-decorator/src/index.ts#L61)

___

### PromSummary

▸ **PromSummary**(`config`): (`target`: `Object` \| `Function`, `propertyKey?`: `string` \| `symbol`, `descriptor?`: `PropertyDescriptor`) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`IMetricConfig`](../wiki/@ralphschuler.prom-metrics-decorator.IMetricConfig)\<`SummaryConfiguration`\<`any`\>\> |

#### Returns

`fn`

▸ (`target`, `propertyKey?`, `descriptor?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `Object` \| `Function` |
| `propertyKey?` | `string` \| `symbol` |
| `descriptor?` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[index.ts:61](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/prom-metrics-decorator/src/index.ts#L61)
