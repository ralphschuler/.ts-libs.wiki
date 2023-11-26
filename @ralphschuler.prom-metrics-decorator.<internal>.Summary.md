# Class: Summary\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).Summary

A summary samples observations

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` = `string` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary#constructor)

### Methods

- [get](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary#get)
- [labels](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary#labels)
- [observe](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary#observe)
- [remove](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary#remove)
- [reset](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary#reset)
- [startTimer](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary#starttimer)

## Constructors

### constructor

• **new Summary**\<`T`\>(`configuration`): [`Summary`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` = `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `configuration` | [`SummaryConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration)\<`T`\> | Configuration when creating Summary metric. Name and Help is mandatory |

#### Returns

[`Summary`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary)\<`T`\>

#### Defined in

node_modules/prom-client/index.d.ts:506

## Methods

### get

▸ **get**(): `Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValueWithName`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvaluewithname)\<`T`\>\>\>

Get summary metric object

#### Returns

`Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValueWithName`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvaluewithname)\<`T`\>\>\>

#### Defined in

node_modules/prom-client/index.d.ts:523

___

### labels

▸ **labels**(`...values`): [`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary.Internal)\<`T`\>

Return the child for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...values` | `string`[] | Label values |

#### Returns

[`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary.Internal)\<`T`\>

Configured summary with given labels

#### Defined in

node_modules/prom-client/index.d.ts:543

▸ **labels**(`labels`): [`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary.Internal)\<`T`\>

Return the child for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

[`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary.Internal)\<`T`\>

Configured counter with given labels

#### Defined in

node_modules/prom-client/index.d.ts:550

___

### observe

▸ **observe**(`value`): `void`

Observe value in summary

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to observe |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:512

▸ **observe**(`labels`, `value`): `void`

Observe value for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |
| `value` | `number` | Value to observe |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:518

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

node_modules/prom-client/index.d.ts:556

▸ **remove**(`labels`): `void`

Remove metrics for the given label values

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:562

___

### reset

▸ **reset**(): `void`

Reset all values in the summary

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:536

___

### startTimer

▸ **startTimer**(`labels?`): (`labels?`: [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\>) => `number`

Start a timer. Calling the returned function will observe the duration in
seconds in the summary.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

`fn`

Function to invoke when timer should be stopped

▸ (`labels?`): `number`

Start a timer. Calling the returned function will observe the duration in
seconds in the summary.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

##### Returns

`number`

Function to invoke when timer should be stopped

#### Defined in

node_modules/prom-client/index.d.ts:531
