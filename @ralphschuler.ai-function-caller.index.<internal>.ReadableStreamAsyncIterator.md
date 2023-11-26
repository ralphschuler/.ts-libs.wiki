# Interface: ReadableStreamAsyncIterator\<R\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ReadableStreamAsyncIterator

An async iterator returned by [ReadableStream.values](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#values).

## Type parameters

| Name |
| :------ |
| `R` |

## Hierarchy

- [`AsyncIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator)\<`R`\>

  ↳ **`ReadableStreamAsyncIterator`**

## Table of contents

### Methods

- [next](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamAsyncIterator#next-1)
- [return](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamAsyncIterator#return-1)
- [throw](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamAsyncIterator#throw-1)

## Methods

### next

▸ **next**(): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`R`, `undefined`\>\>

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`R`, `undefined`\>\>

#### Overrides

[AsyncIterator](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator).[next](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#next)

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:230

___

### return

▸ **return**(`value?`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`any`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `value?` | `any` |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`any`, `any`\>\>

#### Overrides

[AsyncIterator](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator).[return](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#return)

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:231

___

### throw

▸ **throw**(`e?`): `Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`R`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `e?` | `any` |

#### Returns

`Promise`\<[`IteratorResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#iteratorresult)\<`R`, `any`\>\>

#### Inherited from

[AsyncIterator](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator).[throw](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator#throw)

#### Defined in

node_modules/typescript/lib/lib.es2018.asynciterable.d.ts:34
