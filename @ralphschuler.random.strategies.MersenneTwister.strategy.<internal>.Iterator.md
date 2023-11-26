# Interface: Iterator\<T, TReturn, TNext\>

[strategies/MersenneTwister.strategy](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy).[\<internal\>](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E).Iterator

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `TReturn` | `any` |
| `TNext` | `undefined` |

## Hierarchy

- **`Iterator`**

  ↳ [`IterableIterator`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.IterableIterator)

## Table of contents

### Methods

- [next](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.Iterator#next)
- [return](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.Iterator#return)
- [throw](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.Iterator#throw)

## Methods

### next

▸ **next**(`...args`): [`IteratorResult`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [] \| [`TNext`] |

#### Returns

[`IteratorResult`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:43

___

### return

▸ **return**(`value?`): [`IteratorResult`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `value?` | `TReturn` |

#### Returns

[`IteratorResult`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:44

___

### throw

▸ **throw**(`e?`): [`IteratorResult`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `e?` | `any` |

#### Returns

[`IteratorResult`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:45
