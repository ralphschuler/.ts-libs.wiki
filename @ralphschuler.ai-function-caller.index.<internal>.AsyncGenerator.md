# Interface: AsyncGenerator\<T, TReturn, TNext\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AsyncGenerator

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `TReturn` | `any` |
| `TNext` | `unknown` |

## Hierarchy

- [`AsyncIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator)\<`T`, `TReturn`, `TNext`\>

  ↳ **`AsyncGenerator`**

## Table of contents

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator#%5Basynciterator%5D)
- [next](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator#next)
- [return](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator#return)
- [throw](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator#throw)

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<`T`, `TReturn`, `TNext`\>

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<`T`, `TReturn`, `TNext`\>

#### Defined in

node_modules/typescript/lib/lib.es2018.asyncgenerator.d.ts:26

___

### next

▸ **next**(`...args`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [] \| [`TNext`] |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Overrides

[AsyncIterator](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator).[next](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#next)

#### Defined in

node_modules/typescript/lib/lib.es2018.asyncgenerator.d.ts:23

___

### return

▸ **return**(`value`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `TReturn` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`TReturn`\> |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Overrides

[AsyncIterator](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator).[return](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#return)

#### Defined in

node_modules/typescript/lib/lib.es2018.asyncgenerator.d.ts:24

___

### throw

▸ **throw**(`e`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `e` | `any` |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>\>

#### Overrides

[AsyncIterator](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator).[throw](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#throw)

#### Defined in

node_modules/typescript/lib/lib.es2018.asyncgenerator.d.ts:25
