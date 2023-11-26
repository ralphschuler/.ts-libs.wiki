# Interface: Internal\<T\>

[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).[Gauge](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge).Internal

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

## Table of contents

### Methods

- [dec](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge.Internal#dec)
- [inc](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge.Internal#inc)
- [set](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge.Internal#set)
- [setToCurrentTime](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge.Internal#settocurrenttime)
- [startTimer](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge.Internal#starttimer)

## Methods

### dec

▸ **dec**(`value?`): `void`

Decrement with value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value?` | `number` | The value to decrement with |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:363

___

### inc

▸ **inc**(`value?`): `void`

Increment gauge with value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value?` | `number` | The value to increment with |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:357

___

### set

▸ **set**(`value`): `void`

Set gauges value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to set |

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:369

___

### setToCurrentTime

▸ **setToCurrentTime**(): `void`

Set gauge value to current epoch time in ms

#### Returns

`void`

#### Defined in

node_modules/prom-client/index.d.ts:374

___

### startTimer

▸ **startTimer**(): (`labels?`: [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\>) => `number`

Start a timer. Calling the returned function will set the gauge's value
to the observed duration in seconds.

#### Returns

`fn`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

▸ (`labels?`): `number`

Start a timer. Calling the returned function will set the gauge's value
to the observed duration in seconds.

##### Parameters

| Name | Type |
| :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> |

##### Returns

`number`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

#### Defined in

node_modules/prom-client/index.d.ts:382
