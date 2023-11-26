# Interface: Internal\<T\>

[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).[Summary](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary).Internal

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

## Table of contents

### Methods

- [observe](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary.Internal#observe)
- [startTimer](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary.Internal#starttimer)

## Methods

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

node_modules/prom-client/index.d.ts:571

___

### startTimer

▸ **startTimer**(): (`labels?`: [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\>) => `number`

Start a timer. Calling the returned function will observe the
duration in seconds in the summary.

#### Returns

`fn`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

▸ (`labels?`): `number`

Start a timer. Calling the returned function will observe the
duration in seconds in the summary.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `labels?` | [`Partial`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#partial)\<[`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`T`, `string` \| `number`\>\> | Object with label keys and values |

##### Returns

`number`

Function to invoke when timer should be stopped. The value it
returns is the timed duration.

#### Defined in

node_modules/prom-client/index.d.ts:580
