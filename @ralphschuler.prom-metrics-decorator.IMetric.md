# Interface: IMetric\<T\>

[@ralphschuler/prom-metrics-decorator](../wiki/@ralphschuler.prom-metrics-decorator).IMetric

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Metric`\<`any`\> |

## Table of contents

### Properties

- [labelValues](../wiki/@ralphschuler.prom-metrics-decorator.IMetric#labelvalues)
- [metric](../wiki/@ralphschuler.prom-metrics-decorator.IMetric#metric)
- [track](../wiki/@ralphschuler.prom-metrics-decorator.IMetric#track)

## Properties

### labelValues

• `Optional` **labelValues**: `Record`\<`string`, `string` \| `number`\>

#### Defined in

[index.ts:39](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/prom-metrics-decorator/src/index.ts#L39)

___

### metric

• **metric**: `T`

#### Defined in

[index.ts:38](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/prom-metrics-decorator/src/index.ts#L38)

___

### track

• `Optional` **track**: [`TrackOption`](../wiki/@ralphschuler.prom-metrics-decorator.TrackOption)

#### Defined in

[index.ts:40](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/prom-metrics-decorator/src/index.ts#L40)
