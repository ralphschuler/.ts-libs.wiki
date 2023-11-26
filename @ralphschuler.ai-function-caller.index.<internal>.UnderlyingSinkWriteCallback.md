# Interface: UnderlyingSinkWriteCallback\<W\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).UnderlyingSinkWriteCallback

## Type parameters

| Name |
| :------ |
| `W` |

## Callable

### UnderlyingSinkWriteCallback

▸ **UnderlyingSinkWriteCallback**(`chunk`, `controller`): `void` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `chunk` | `W` |
| `controller` | [`WritableStreamDefaultController`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#writablestreamdefaultcontroller) |

#### Returns

`void` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`void`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:102
