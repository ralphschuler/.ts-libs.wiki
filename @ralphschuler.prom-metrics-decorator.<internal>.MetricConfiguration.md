# Interface: MetricConfiguration\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).MetricConfiguration

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

## Hierarchy

- **`MetricConfiguration`**

  ↳ [`CounterConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.CounterConfiguration)

  ↳ [`GaugeConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration)

  ↳ [`HistogramConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.HistogramConfiguration)

  ↳ [`SummaryConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.SummaryConfiguration)

## Table of contents

### Properties

- [aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#aggregator)
- [collect](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#collect)
- [help](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#help)
- [labelNames](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#labelnames)
- [name](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#name)
- [registers](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#registers)

## Properties

### aggregator

• `Optional` **aggregator**: [`Aggregator`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#aggregator)

#### Defined in

node_modules/prom-client/index.d.ts:168

___

### collect

• `Optional` **collect**: [`CollectFunction`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#collectfunction)\<`any`\>

#### Defined in

node_modules/prom-client/index.d.ts:169

___

### help

• **help**: `string`

#### Defined in

node_modules/prom-client/index.d.ts:165

___

### labelNames

• `Optional` **labelNames**: `T`[] \| readonly `T`[]

#### Defined in

node_modules/prom-client/index.d.ts:166

___

### name

• **name**: `string`

#### Defined in

node_modules/prom-client/index.d.ts:164

___

### registers

• `Optional` **registers**: [`Registry`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Registry)[]

#### Defined in

node_modules/prom-client/index.d.ts:167
