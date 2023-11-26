# Class: Counter\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).Counter

A counter is a cumulative metric that represents a single numerical value that only ever goes up

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` = `string` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter#constructor)

### Methods

- [get](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter#get)
- [inc](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter#inc)
- [labels](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter#labels)
- [remove](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter#remove)
- [reset](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter#reset)

## Constructors

### constructor

• **new Counter**\<`T`\>(`configuration`): [`Counter`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` = `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `configuration` | [`CounterConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.CounterConfiguration)\<`T`\> | Configuration when creating a Counter metric. Name and Help is required. |

#### Returns

[`Counter`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter)\<`T`\>

#### Defined in

node_modules/prom-client/index.d.ts:184

## Methods

### get

▸ **get**(): `Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValue`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvalue)\<`T`\>\>\>

Get counter metric object

#### Returns

`Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValue`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvalue)\<`T`\>\>\>

#### Defined in

node_modules/prom-client/index.d.ts:202

___

### inc

▸ **inc**(`labels`, `value?`): `void`

Increment for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |
| `value?` | `number` | The number to increment with |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:191

▸ **inc**(`value?`): `void`

Increment with value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value?` | `number` | The value to increment with |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:197

___

### labels

▸ **labels**(`...values`): [`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter.Internal)

Return the child for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...values` | `string`[] | Label values |

#### Returns

[`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter.Internal)

Configured counter with given labels

#### Defined in

node_modules/prom-client/index.d.ts:209

▸ **labels**(`labels`): [`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter.Internal)

Return the child for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

[`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Counter.Internal)

Configured counter with given labels

#### Defined in

node_modules/prom-client/index.d.ts:216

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

node_modules/prom-client/index.d.ts:227

▸ **remove**(`labels`): `void`

Remove metrics for the given label values

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:233

___

### reset

▸ **reset**(): `void`

Reset counter values

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:221
