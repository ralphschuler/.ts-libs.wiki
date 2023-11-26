# Class: Registry

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).Registry

Container for all registered metrics

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#constructor)

### Properties

- [contentType](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#contenttype)

### Methods

- [clear](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#clear)
- [getMetricsAsArray](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#getmetricsasarray)
- [getMetricsAsJSON](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#getmetricsasjson)
- [getSingleMetric](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#getsinglemetric)
- [getSingleMetricAsString](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#getsinglemetricasstring)
- [metrics](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#metrics)
- [registerMetric](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#registermetric)
- [removeSingleMetric](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#removesinglemetric)
- [resetMetrics](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#resetmetrics)
- [setDefaultLabels](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#setdefaultlabels)
- [merge](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry#merge)

## Constructors

### constructor

• **new Registry**(): [`Registry`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry)

#### Returns

[`Registry`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry)

## Properties

### contentType

• **contentType**: `string`

Gets the Content-Type of the metrics for use in the response headers.

#### Defined in

node_modules/prom-client/index.d.ts:67

## Methods

### clear

▸ **clear**(): `void`

Remove all metrics from the registry

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:16

___

### getMetricsAsArray

▸ **getMetricsAsArray**(): [`MetricObject`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject)[]

Get all metrics as objects

#### Returns

[`MetricObject`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject)[]

#### Defined in

node_modules/prom-client/index.d.ts:37

___

### getMetricsAsJSON

▸ **getMetricsAsJSON**(): `Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValue`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvalue)\<`string`\>\>[]\>

Get all metrics as objects

#### Returns

`Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValue`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvalue)\<`string`\>\>[]\>

#### Defined in

node_modules/prom-client/index.d.ts:32

___

### getSingleMetric

▸ **getSingleMetric**\<`T`\>(`name`): `undefined` \| [`Metric`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metric)\<`T`\>

Get a single metric

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | The name of the metric |

#### Returns

`undefined` \| [`Metric`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metric)\<`T`\>

#### Defined in

node_modules/prom-client/index.d.ts:49

___

### getSingleMetricAsString

▸ **getSingleMetricAsString**(`name`): `Promise`\<`string`\>

Get a string representation of a single metric by name

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | The name of the metric |

#### Returns

`Promise`\<`string`\>

#### Defined in

node_modules/prom-client/index.d.ts:62

___

### metrics

▸ **metrics**(): `Promise`\<`string`\>

Get string representation for all metrics

#### Returns

`Promise`\<`string`\>

#### Defined in

node_modules/prom-client/index.d.ts:11

___

### registerMetric

▸ **registerMetric**\<`T`\>(`metric`): `void`

Register metric to register

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `metric` | [`Metric`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metric)\<`T`\> | Metric to add to register |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:27

___

### removeSingleMetric

▸ **removeSingleMetric**(`name`): `void`

Remove a single metric

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | The name of the metric to remove |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:43

___

### resetMetrics

▸ **resetMetrics**(): `void`

Reset all metrics in the registry

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:21

___

### setDefaultLabels

▸ **setDefaultLabels**(`labels`): `void`

Set static labels to every metric emitted by this registry

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Object`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#object) | of name/value pairs: { defaultLabel: "value", anotherLabel: "value 2" } |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:56

___

### merge

▸ **merge**(`registers`): [`Registry`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry)

Merge registers

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `registers` | [`Registry`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry)[] | The registers you want to merge together |

#### Returns

[`Registry`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry)

#### Defined in

node_modules/prom-client/index.d.ts:73
