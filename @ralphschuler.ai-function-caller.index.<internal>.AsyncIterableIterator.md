# Interface: AsyncIterableIterator\<T\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AsyncIterableIterator

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- [`AsyncIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator)\<`T`\>

  ↳ **`AsyncIterableIterator`**

## Table of contents

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator#%5Basynciterator%5D)
- [next](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator#next)
- [return](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator#return)
- [throw](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator#throw)

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncIterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator)\<`T`\>

#### Returns

[`AsyncIterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator)\<`T`\>

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:42

___

### next

▸ **next**(`...args`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [] \| [`undefined`] |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>\>

#### Inherited from

[AsyncIterator](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator).[next](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#next)

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:32

___

### return

▸ **return**(`value?`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `value?` | `any` |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>\>

#### Inherited from

[AsyncIterator](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator).[return](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#return)

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:33

___

### throw

▸ **throw**(`e?`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `e?` | `any` |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>\>

#### Inherited from

[AsyncIterator](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator).[throw](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#throw)

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:34
