# Interface: Internal\<T\>

[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).[Histogram](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram).Internal

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

## Table of contents

### Methods

- [observe](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram.Internal#observe)
- [startTimer](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram.Internal#starttimer)

## Methods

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

node_modules/prom-client/index.d.ts:470

___

### startTimer

▸ **startTimer**(): (`labels?`: [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\>) => `void`

Start a timer. Calling the returned function will observe the
duration in seconds in the histogram.

#### Returns

`fn`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

▸ (`labels?`): `void`

Start a timer. Calling the returned function will observe the
duration in seconds in the histogram.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

##### Returns

`void`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

#### Defined in

node_modules/prom-client/index.d.ts:479
