# Class: Histogram\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).Histogram

A histogram samples observations (usually things like request durations or response sizes) and counts them in configurable buckets

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` = `string` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram#constructor)

### Methods

- [get](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram#get)
- [labels](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram#labels)
- [observe](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram#observe)
- [remove](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram#remove)
- [reset](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram#reset)
- [startTimer](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram#starttimer)
- [zero](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram#zero)

## Constructors

### constructor

• **new Histogram**\<`T`\>(`configuration`): [`Histogram`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` = `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `configuration` | [`HistogramConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration)\<`T`\> | Configuration when creating the Histogram. Name and Help is mandatory |

#### Returns

[`Histogram`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram)\<`T`\>

#### Defined in

node_modules/prom-client/index.d.ts:399

## Methods

### get

▸ **get**(): `Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValueWithName`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvaluewithname)\<`T`\>\>\>

Get histogram metric object

#### Returns

`Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValueWithName`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvaluewithname)\<`T`\>\>\>

#### Defined in

node_modules/prom-client/index.d.ts:416

___

### labels

▸ **labels**(`...values`): [`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram.Internal)\<`T`\>

Return the child for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...values` | `string`[] | Label values |

#### Returns

[`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram.Internal)\<`T`\>

Configured histogram with given labels

#### Defined in

node_modules/prom-client/index.d.ts:442

▸ **labels**(`labels`): [`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram.Internal)\<`T`\>

Return the child for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

[`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram.Internal)\<`T`\>

Configured counter with given labels

#### Defined in

node_modules/prom-client/index.d.ts:449

___

### observe

▸ **observe**(`value`): `void`

Observe value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to observe |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:405

▸ **observe**(`labels`, `value`): `void`

Observe value for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |
| `value` | `number` | The value to observe |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:411

___

### remove

▸ **remove**(`...values`): `void`

Remove metrics for the given label values

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...values` | `string`[] | Label values |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:455

▸ **remove**(`labels`): `void`

Remove metrics for the given label values

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:461

___

### reset

▸ **reset**(): `void`

Reset histogram values

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:430

___

### startTimer

▸ **startTimer**(`labels?`): (`labels?`: [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\>) => `number`

Start a timer. Calling the returned function will observe the duration in
seconds in the histogram.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

`fn`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

▸ (`labels?`): `number`

Start a timer. Calling the returned function will observe the duration in
seconds in the histogram.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

##### Returns

`number`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

#### Defined in

node_modules/prom-client/index.d.ts:425

___

### zero

▸ **zero**(`labels`): `void`

Initialize the metrics for the given combination of labels to zero

#### Parameters

| Name | Type |
| :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:435
