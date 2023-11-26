# Interface: HistogramConfiguration\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).HistogramConfiguration

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

## Hierarchy

- [`MetricConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration)\<`T`\>

  ↳ **`HistogramConfiguration`**

## Table of contents

### Properties

- [aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration#aggregator)
- [buckets](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration#buckets)
- [collect](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration#collect)
- [help](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration#help)
- [labelNames](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration#labelnames)
- [name](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration#name)
- [registers](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration#registers)

## Properties

### aggregator

• `Optional` **aggregator**: [`Aggregator`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#aggregator)

#### Inherited from

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#aggregator)

#### Defined in

node_modules/prom-client/index.d.ts:168

___

### buckets

• `Optional` **buckets**: `number`[]

#### Defined in

node_modules/prom-client/index.d.ts:388

___

### collect

• `Optional` **collect**: [`CollectFunction`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#collectfunction)\<[`Histogram`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Histogram)\<`T`\>\>

#### Overrides

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[collect](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#collect)

#### Defined in

node_modules/prom-client/index.d.ts:389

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

### name

• **name**: `string`

#### Inherited from

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[name](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#name)

#### Defined in

node_modules/prom-client/index.d.ts:164

___

### registers

• `Optional` **registers**: [`Registry`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry)[]

#### Inherited from

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[registers](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#registers)

#### Defined in

node_modules/prom-client/index.d.ts:167
