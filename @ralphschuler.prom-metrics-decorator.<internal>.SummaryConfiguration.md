# Interface: SummaryConfiguration\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).SummaryConfiguration

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

## Hierarchy

- [`MetricConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration)\<`T`\>

  ↳ **`SummaryConfiguration`**

## Table of contents

### Properties

- [ageBuckets](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#agebuckets)
- [aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#aggregator)
- [collect](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#collect)
- [compressCount](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#compresscount)
- [help](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#help)
- [labelNames](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#labelnames)
- [maxAgeSeconds](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#maxageseconds)
- [name](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#name)
- [percentiles](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#percentiles)
- [registers](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration#registers)

## Properties

### ageBuckets

• `Optional` **ageBuckets**: `number`

#### Defined in

node_modules/prom-client/index.d.ts:494

___

### aggregator

• `Optional` **aggregator**: [`Aggregator`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#aggregator)

#### Inherited from

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#aggregator)

#### Defined in

node_modules/prom-client/index.d.ts:168

___

### collect

• `Optional` **collect**: [`CollectFunction`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#collectfunction)\<[`Summary`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Summary)\<`T`\>\>

#### Overrides

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[collect](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#collect)

#### Defined in

node_modules/prom-client/index.d.ts:496

___

### compressCount

• `Optional` **compressCount**: `number`

#### Defined in

node_modules/prom-client/index.d.ts:495

___

### help

• **help**: `string`

#### Inherited from

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[help](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#help)

#### Defined in

node_modules/prom-client/index.d.ts:165

___

### labelNames

• `Optional` **labelNames**: `T`[] \| readonly `T`[]

#### Inherited from

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[labelNames](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#labelnames)

#### Defined in

node_modules/prom-client/index.d.ts:166

___

### maxAgeSeconds

• `Optional` **maxAgeSeconds**: `number`

#### Defined in

node_modules/prom-client/index.d.ts:493

___

### name

• **name**: `string`

#### Inherited from

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[name](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#name)

#### Defined in

node_modules/prom-client/index.d.ts:164

___

### percentiles

• `Optional` **percentiles**: `number`[]

#### Defined in

node_modules/prom-client/index.d.ts:492

___

### registers

• `Optional` **registers**: [`Registry`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry)[]

#### Inherited from

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[registers](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#registers)

#### Defined in

node_modules/prom-client/index.d.ts:167
