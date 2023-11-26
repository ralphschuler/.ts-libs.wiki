# Interface: AsyncIterator\<T, TReturn, TNext\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AsyncIterator

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `TReturn` | `any` |
| `TNext` | `undefined` |

## Hierarchy

- **`AsyncIterator`**

  ↳ [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)

  ↳ [`AsyncIterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator)

  ↳ [`ReadableStreamAsyncIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamAsyncIterator)

  ↳ [`ReadableStreamAsyncIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamAsyncIterator)

## Table of contents

### Methods

- [next](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#next)
- [return](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#return)
- [throw](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#throw)

## Methods

### next

▸ **next**(`...args`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [] \| [`TNext`] |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:32

___

### return

▸ **return**(`value?`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `value?` | `TReturn` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`TReturn`\> |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:33

___

### throw

▸ **throw**(`e?`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `e?` | `any` |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:34
