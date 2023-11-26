# Interface: AsyncIterator\<T, TReturn, TNext\>

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).AsyncIterator

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `TReturn` | `any` |
| `TNext` | `undefined` |

## Hierarchy

- **`AsyncIterator`**

  ↳ [`AsyncIterableIterator`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.AsyncIterableIterator)

  ↳ [`AsyncGenerator`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.AsyncGenerator)

## Table of contents

### Methods

- [next](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.AsyncIterator#next)
- [return](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.AsyncIterator#return)
- [throw](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.AsyncIterator#throw)

## Methods

### next

▸ **next**(`...args`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [] \| [`TNext`] |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:32

___

### return

▸ **return**(`value?`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `value?` | `TReturn` \| [`PromiseLike`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.PromiseLike)\<`TReturn`\> |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:33

___

### throw

▸ **throw**(`e?`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `e?` | `any` |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:34
