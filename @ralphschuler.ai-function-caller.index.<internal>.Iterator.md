# Interface: Iterator\<T, TReturn, TNext\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).Iterator

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `TReturn` | `any` |
| `TNext` | `undefined` |

## Hierarchy

- **`Iterator`**

  ↳ [`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)

## Table of contents

### Methods

- [next](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterator#next)
- [return](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterator#return)
- [throw](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterator#throw)

## Methods

### next

▸ **next**(`...args`): [`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [] \| [`TNext`] |

#### Returns

[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:43

___

### return

▸ **return**(`value?`): [`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `value?` | `TReturn` |

#### Returns

[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:44

___

### throw

▸ **throw**(`e?`): [`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `e?` | `any` |

#### Returns

[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `TReturn`\>

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:45
