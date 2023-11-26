# Interface: UnderlyingSinkWriteCallback\<W\>

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).UnderlyingSinkWriteCallback

## Type parameters

| Name |
| :------ |
| `W` |

## Callable

### UnderlyingSinkWriteCallback

▸ **UnderlyingSinkWriteCallback**(`chunk`, `controller`): `void` \| [`PromiseLike`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.PromiseLike)\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `chunk` | `W` |
| `controller` | [`WritableStreamDefaultController`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#writablestreamdefaultcontroller) |

#### Returns

`void` \| [`PromiseLike`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.PromiseLike)\<`void`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:102
