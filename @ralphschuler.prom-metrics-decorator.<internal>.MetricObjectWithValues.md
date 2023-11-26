# Interface: MetricObjectWithValues\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).[\<internal\>](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E).MetricObjectWithValues

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`MetricValue`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metricvalue)\<`string`\> |

## Hierarchy

- [`MetricObject`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject)

  ↳ **`MetricObjectWithValues`**

## Table of contents

### Properties

- [aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues#aggregator)
- [collect](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues#collect)
- [help](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues#help)
- [name](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues#name)
- [type](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues#type)
- [values](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObjectWithValues#values)

## Properties

### aggregator

• **aggregator**: [`Aggregator`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#aggregator)

#### Inherited from

[MetricObject](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject).[aggregator](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject#aggregator)

#### Defined in

node_modules/prom-client/index.d.ts:143

___

### collect

• **collect**: [`CollectFunction`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#collectfunction)\<`any`\>

#### Inherited from

[MetricObject](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject).[collect](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject#collect)

#### Defined in

node_modules/prom-client/index.d.ts:144

___

### help

• **help**: `string`

#### Inherited from

[MetricObject](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject).[help](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject#help)

#### Defined in

node_modules/prom-client/index.d.ts:141

___

### name

• **name**: `string`

#### Inherited from

[MetricObject](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject).[name](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject#name)

#### Defined in

node_modules/prom-client/index.d.ts:140

___

### type

• **type**: [`MetricType`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricType)

#### Inherited from

[MetricObject](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject).[type](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E.MetricObject#type)

#### Defined in

node_modules/prom-client/index.d.ts:142

___

### values

• **values**: `T`[]

#### Defined in

node_modules/prom-client/index.d.ts:149
