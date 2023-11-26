# Class: Gauge\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).Gauge

A gauge is a metric that represents a single numerical value that can arbitrarily go up and down.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` = `string` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#constructor)

### Methods

- [dec](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#dec)
- [get](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#get)
- [inc](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#inc)
- [labels](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#labels)
- [remove](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#remove)
- [reset](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#reset)
- [set](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#set)
- [setToCurrentTime](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#settocurrenttime)
- [startTimer](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge#starttimer)

## Constructors

### constructor

• **new Gauge**\<`T`\>(`configuration`): [`Gauge`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` = `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `configuration` | [`GaugeConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration)\<`T`\> | Configuration when creating a Gauge metric. Name and Help is mandatory |

#### Returns

[`Gauge`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge)\<`T`\>

#### Defined in

node_modules/prom-client/index.d.ts:258

## Methods

### dec

▸ **dec**(`labels`, `value?`): `void`

Decrement gauge

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |
| `value?` | `number` | Value to decrement with |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:278

▸ **dec**(`value?`): `void`

Decrement gauge

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value?` | `number` | The value to decrement with |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:284

___

### get

▸ **get**(): `Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValue`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvalue)\<`T`\>\>\>

Get gauge metric object

#### Returns

`Promise`\<[`MetricObjectWithValues`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues)\<[`MetricValue`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvalue)\<`T`\>\>\>

#### Defined in

node_modules/prom-client/index.d.ts:302

___

### inc

▸ **inc**(`labels`, `value?`): `void`

Increment gauge for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |
| `value?` | `number` | The value to increment with |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:265

▸ **inc**(`value?`): `void`

Increment gauge

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value?` | `number` | The value to increment with |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:271

___

### labels

▸ **labels**(`...values`): [`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge.Internal)\<`T`\>

Return the child for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...values` | `string`[] | Label values |

#### Returns

[`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge.Internal)\<`T`\>

Configured gauge with given labels

#### Defined in

node_modules/prom-client/index.d.ts:324

▸ **labels**(`labels`): [`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge.Internal)\<`T`\>

Return the child for given labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

[`Internal`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge.Internal)\<`T`\>

Configured counter with given labels

#### Defined in

node_modules/prom-client/index.d.ts:331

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

node_modules/prom-client/index.d.ts:342

▸ **remove**(`labels`): `void`

Remove metrics for the given label values

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:348

___

### reset

▸ **reset**(): `void`

Reset gauge values

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:336

___

### set

▸ **set**(`labels`, `value`): `void`

Set gauge value for labels

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |
| `value` | `number` | The value to set |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:291

▸ **set**(`value`): `void`

Set gauge value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to set |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:297

___

### setToCurrentTime

▸ **setToCurrentTime**(`labels?`): `void`

Set gauge value to current epoch time in ms

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:308

___

### startTimer

▸ **startTimer**(`labels?`): (`labels?`: [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\>) => `number`

Start a timer. Calling the returned function will set the gauge's value
to the observed duration in seconds.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

#### Returns

`fn`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

▸ (`labels?`): `number`

Start a timer. Calling the returned function will set the gauge's value
to the observed duration in seconds.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

##### Returns

`number`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

#### Defined in

node_modules/prom-client/index.d.ts:317
