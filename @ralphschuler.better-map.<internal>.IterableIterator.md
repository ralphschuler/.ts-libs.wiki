# Interface: IterableIterator\<T\>

[@ralphschuler/better-map](../wiki/@ralphschuler.better-map).[\<internal\>](../wiki/@ralphschuler.better-map.%3Cinternal%3E).IterableIterator

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- [`Iterator`](../wiki/@ralphschuler.better-map.%3Cinternal%3E.Iterator)\<`T`\>

  ↳ **`IterableIterator`**

## Table of contents

### Methods

- [[iterator]](../wiki/@ralphschuler.better-map.%3Cinternal%3E.IterableIterator#%5Biterator%5D)
- [next](../wiki/@ralphschuler.better-map.%3Cinternal%3E.IterableIterator#next)
- [return](../wiki/@ralphschuler.better-map.%3Cinternal%3E.IterableIterator#return)
- [throw](../wiki/@ralphschuler.better-map.%3Cinternal%3E.IterableIterator#throw)

## Methods

### [iterator]

▸ **[iterator]**(): [`IterableIterator`](../wiki/@ralphschuler.better-map.%3Cinternal%3E.IterableIterator)\<`T`\>

#### Returns

[`IterableIterator`](../wiki/@ralphschuler.better-map.%3Cinternal%3E.IterableIterator)\<`T`\>

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:53

___

### next

▸ **next**(`...args`): [`IteratorResult`](../wiki/@ralphschuler.better-map.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [] \| [`undefined`] |

#### Returns

[`IteratorResult`](../wiki/@ralphschuler.better-map.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>

#### Inherited from

[Iterator](../wiki/@ralphschuler.better-map.%3Cinternal%3E.Iterator).[next](../wiki/@ralphschuler.better-map.%3Cinternal%3E.Iterator#next)

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:43

___

### return

▸ **return**(`value?`): [`IteratorResult`](../wiki/@ralphschuler.better-map.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `value?` | `any` |

#### Returns

[`IteratorResult`](../wiki/@ralphschuler.better-map.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>

#### Inherited from

[Iterator](../wiki/@ralphschuler.better-map.%3Cinternal%3E.Iterator).[return](../wiki/@ralphschuler.better-map.%3Cinternal%3E.Iterator#return)

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:44

___

### throw

▸ **throw**(`e?`): [`IteratorResult`](../wiki/@ralphschuler.better-map.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `e?` | `any` |

#### Returns

[`IteratorResult`](../wiki/@ralphschuler.better-map.%3Cinternal%3E#iteratorresult)\<`T`, `any`\>

#### Inherited from

[Iterator](../wiki/@ralphschuler.better-map.%3Cinternal%3E.Iterator).[throw](../wiki/@ralphschuler.better-map.%3Cinternal%3E.Iterator#throw)

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:45
