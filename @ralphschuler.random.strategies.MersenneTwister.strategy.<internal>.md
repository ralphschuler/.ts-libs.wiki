# Module: \<internal\>

## Table of contents

### Interfaces

- [ArrayLike](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.ArrayLike)
- [Buffer](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.Buffer)
- [BufferConstructor](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.BufferConstructor)
- [IterableIterator](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.IterableIterator)
- [Iterator](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.Iterator)
- [IteratorReturnResult](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.IteratorReturnResult)
- [IteratorYieldResult](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.IteratorYieldResult)
- [SharedArrayBuffer](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.SharedArrayBuffer)
- [SharedArrayBufferConstructor](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.SharedArrayBufferConstructor)

### Type Aliases

- [ArrayBufferLike](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#arraybufferlike)
- [BufferEncoding](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#bufferencoding)
- [IteratorResult](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#iteratorresult)
- [WithImplicitCoercion](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#withimplicitcoercion)

### Variables

- [Buffer](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer)
- [SharedArrayBuffer](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#sharedarraybuffer)

## Type Aliases

### ArrayBufferLike

Ƭ **ArrayBufferLike**: `ArrayBufferTypes`[keyof `ArrayBufferTypes`]

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1707

___

### BufferEncoding

Ƭ **BufferEncoding**: ``"ascii"`` \| ``"utf8"`` \| ``"utf-8"`` \| ``"utf16le"`` \| ``"utf-16le"`` \| ``"ucs2"`` \| ``"ucs-2"`` \| ``"base64"`` \| ``"base64url"`` \| ``"latin1"`` \| ``"binary"`` \| ``"hex"``

#### Defined in

node_modules/@types/node/buffer.d.ts:232

___

### IteratorResult

Ƭ **IteratorResult**\<`T`, `TReturn`\>: [`IteratorYieldResult`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.IteratorYieldResult)\<`T`\> \| [`IteratorReturnResult`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.IteratorReturnResult)\<`TReturn`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `TReturn` | `any` |

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:39

___

### WithImplicitCoercion

Ƭ **WithImplicitCoercion**\<`T`\>: `T` \| \{ `valueOf`: () => `T`  }

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

node_modules/@types/node/buffer.d.ts:245

## Variables

### Buffer

• **Buffer**: [`BufferConstructor`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.BufferConstructor)

#### Defined in

node_modules/@types/node/buffer.d.ts:631

node_modules/@types/node/buffer.d.ts:2314

___

### SharedArrayBuffer

• **SharedArrayBuffer**: [`SharedArrayBufferConstructor`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E.SharedArrayBufferConstructor)

#### Defined in

node_modules/typescript/lib/lib.es2017.sharedmemory.d.ts:22

node_modules/typescript/lib/lib.es2017.sharedmemory.d.ts:40
