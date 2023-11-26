# Interface: GaugeConfiguration\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).GaugeConfiguration

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

## Hierarchy

- [`MetricConfiguration`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration)\<`T`\>

  ↳ **`GaugeConfiguration`**

## Table of contents

### Properties

- [aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration#aggregator)
- [collect](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration#collect)
- [help](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration#help)
- [labelNames](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration#labelnames)
- [name](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration#name)
- [registers](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.GaugeConfiguration#registers)

## Properties

### aggregator

• `Optional` **aggregator**: [`Aggregator`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#aggregator)

#### Inherited from

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#aggregator)

#### Defined in

node_modules/prom-client/index.d.ts:168

___

### collect

• `Optional` **collect**: [`CollectFunction`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#collectfunction)\<[`Gauge`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.Gauge)\<`T`\>\>

#### Overrides

[MetricConfiguration](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration).[collect](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricConfiguration#collect)

#### Defined in

node_modules/prom-client/index.d.ts:248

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
