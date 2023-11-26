# Interface: QueuingStrategy\<T\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).QueuingStrategy

A queuing strategy.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

## Table of contents

### Properties

- [highWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.QueuingStrategy#highwatermark-2)
- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.QueuingStrategy#size-2)

## Properties

### highWaterMark

• `Optional` **highWaterMark**: `number`

A non-negative number indicating the high water mark of the stream using this queuing strategy.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:77

___

### size

• `Optional` **size**: [`QueuingStrategySizeCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#queuingstrategysizecallback-1)\<`T`\>

A function that computes and returns the finite non-negative size of the given chunk value.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:81
