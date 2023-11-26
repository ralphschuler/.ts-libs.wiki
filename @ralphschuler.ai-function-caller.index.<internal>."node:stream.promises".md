# Namespace: "node:stream/promises"

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E)."node:stream/promises"

## Table of contents

### Functions

- [finished](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.%22node:stream.promises%22#finished)
- [pipeline](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.%22node:stream.promises%22#pipeline)

## Functions

### finished

▸ **finished**(`stream`, `options?`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `stream` | [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream) \| [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) \| [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream) |
| `options?` | [`FinishedOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.FinishedOptions) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/@types/node/stream/promises.d.ts:10

___

### pipeline

▸ **pipeline**\<`A`, `B`\>(`source`, `destination`, `options?`): [`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`PipelineSource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinesource)\<`any`\> |
| `B` | extends [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`any`\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`any`, `any`\> \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer), `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `source` | `A` |
| `destination` | `B` |
| `options?` | [`PipelineOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.PipelineOptions) |

#### Returns

[`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Defined in

node_modules/@types/node/stream/promises.d.ts:14

▸ **pipeline**\<`A`, `T1`, `B`\>(`source`, `transform1`, `destination`, `options?`): [`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`PipelineSource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinesource)\<`any`\> |
| `T1` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`A`, `any`\> |
| `B` | extends [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`any`\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`any`, `any`\> \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer), `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `source` | `A` |
| `transform1` | `T1` |
| `destination` | `B` |
| `options?` | [`PipelineOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.PipelineOptions) |

#### Returns

[`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Defined in

node_modules/@types/node/stream/promises.d.ts:19

▸ **pipeline**\<`A`, `T1`, `T2`, `B`\>(`source`, `transform1`, `transform2`, `destination`, `options?`): [`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`PipelineSource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinesource)\<`any`\> |
| `T1` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`A`, `any`\> |
| `T2` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`T1`, `any`\> |
| `B` | extends [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`any`\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`any`, `any`\> \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer), `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `source` | `A` |
| `transform1` | `T1` |
| `transform2` | `T2` |
| `destination` | `B` |
| `options?` | [`PipelineOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.PipelineOptions) |

#### Returns

[`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Defined in

node_modules/@types/node/stream/promises.d.ts:29

▸ **pipeline**\<`A`, `T1`, `T2`, `T3`, `B`\>(`source`, `transform1`, `transform2`, `transform3`, `destination`, `options?`): [`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`PipelineSource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinesource)\<`any`\> |
| `T1` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`A`, `any`\> |
| `T2` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`T1`, `any`\> |
| `T3` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`T2`, `any`\> |
| `B` | extends [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`any`\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`any`, `any`\> \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer), `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `source` | `A` |
| `transform1` | `T1` |
| `transform2` | `T2` |
| `transform3` | `T3` |
| `destination` | `B` |
| `options?` | [`PipelineOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.PipelineOptions) |

#### Returns

[`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Defined in

node_modules/@types/node/stream/promises.d.ts:41

▸ **pipeline**\<`A`, `T1`, `T2`, `T3`, `T4`, `B`\>(`source`, `transform1`, `transform2`, `transform3`, `transform4`, `destination`, `options?`): [`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`PipelineSource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinesource)\<`any`\> |
| `T1` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`A`, `any`\> |
| `T2` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`T1`, `any`\> |
| `T3` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`T2`, `any`\> |
| `T4` | extends [`PipelineTransform`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinetransform)\<`T3`, `any`\> |
| `B` | extends [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`any`\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`any`, `any`\> \| [`PipelineDestinationIterableFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationiterablefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\> \| [`PipelineDestinationPromiseFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinedestinationpromisefunction)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer), `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `source` | `A` |
| `transform1` | `T1` |
| `transform2` | `T2` |
| `transform3` | `T3` |
| `transform4` | `T4` |
| `destination` | `B` |
| `options?` | [`PipelineOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.PipelineOptions) |

#### Returns

[`PipelinePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal#pipelinepromise)\<`B`\>

#### Defined in

node_modules/@types/node/stream/promises.d.ts:55

▸ **pipeline**(`streams`, `options?`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `streams` | readonly ([`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream) \| [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) \| [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream))[] |
| `options?` | [`PipelineOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.PipelineOptions) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/@types/node/stream/promises.d.ts:71

▸ **pipeline**(`stream1`, `stream2`, `...streams`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `stream1` | [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream) |
| `stream2` | [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) \| [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream) |
| `...streams` | ([`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) \| [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream) \| [`PipelineOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.PipelineOptions))[] |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/@types/node/stream/promises.d.ts:75
