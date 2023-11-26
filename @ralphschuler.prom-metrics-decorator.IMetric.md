# Interface: IMetric\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).IMetric

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Metric`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#metric)\<`any`\> |

## Table of contents

### Properties

- [labelValues](../wiki/@ralphschuler.prom-metrics-decorator.IMetric#labelvalues)
- [metric](../wiki/@ralphschuler.prom-metrics-decorator.IMetric#metric)
- [track](../wiki/@ralphschuler.prom-metrics-decorator.IMetric#track)

## Properties

### labelValues

• `Optional` **labelValues**: [`Record`](../wiki/@ralphschuler.prom-metrics-decorator.%3Cinternal%3E#record)\<`string`, `string` \| `number`\>

#### Defined in

[packages/prom-metrics-decorator/src/index.ts:39](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/prom-metrics-decorator/src/index.ts#L39)

___

### metric

• **metric**: `T`

#### Defined in

[packages/prom-metrics-decorator/src/index.ts:38](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/prom-metrics-decorator/src/index.ts#L38)

___

### track

• `Optional` **track**: [`TrackOption`](../wiki/@ralphschuler.prom-metrics-decorator.TrackOption)

#### Defined in

[packages/prom-metrics-decorator/src/index.ts:40](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/prom-metrics-decorator/src/index.ts#L40)
