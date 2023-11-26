# Module: \<internal\>

## Table of contents

### Interfaces

- [ArrayLike](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.ArrayLike)
- [Buffer](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.Buffer)
- [BufferConstructor](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.BufferConstructor)
- [IterableIterator](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.IterableIterator)
- [Iterator](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.Iterator)
- [IteratorReturnResult](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.IteratorReturnResult)
- [IteratorYieldResult](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.IteratorYieldResult)
- [SharedArrayBuffer](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.SharedArrayBuffer)
- [SharedArrayBufferConstructor](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.SharedArrayBufferConstructor)

### Type Aliases

- [ArrayBufferLike](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#arraybufferlike)
- [ArrayBufferView](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#arraybufferview)
- [BufferEncoding](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#bufferencoding)
- [IteratorResult](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#iteratorresult)
- [TypedArray](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#typedarray)
- [WithImplicitCoercion](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#withimplicitcoercion)

### Variables

- [Buffer](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#buffer)
- [SharedArrayBuffer](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#sharedarraybuffer)

## Type Aliases

### ArrayBufferLike

Ƭ **ArrayBufferLike**: `ArrayBufferTypes`[keyof `ArrayBufferTypes`]

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1707

___

### ArrayBufferView

Ƭ **ArrayBufferView**: [`TypedArray`](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#typedarray) \| `DataView`

#### Defined in

node_modules/@types/node/globals.d.ts:271

___

### BufferEncoding

Ƭ **BufferEncoding**: ``"ascii"`` \| ``"utf8"`` \| ``"utf-8"`` \| ``"utf16le"`` \| ``"utf-16le"`` \| ``"ucs2"`` \| ``"ucs-2"`` \| ``"base64"`` \| ``"base64url"`` \| ``"latin1"`` \| ``"binary"`` \| ``"hex"``

#### Defined in

node_modules/@types/node/buffer.d.ts:232

___

### IteratorResult

Ƭ **IteratorResult**\<`T`, `TReturn`\>: [`IteratorYieldResult`](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.IteratorYieldResult)\<`T`\> \| [`IteratorReturnResult`](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.IteratorReturnResult)\<`TReturn`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `TReturn` | `any` |

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:39

___

### TypedArray

Ƭ **TypedArray**: `Uint8Array` \| `Uint8ClampedArray` \| `Uint16Array` \| `Uint32Array` \| `Int8Array` \| `Int16Array` \| `Int32Array` \| `BigUint64Array` \| `BigInt64Array` \| `Float32Array` \| `Float64Array`

#### Defined in

node_modules/@types/node/globals.d.ts:259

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

• **Buffer**: [`BufferConstructor`](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.BufferConstructor)

#### Defined in

node_modules/@types/node/buffer.d.ts:631

node_modules/@types/node/buffer.d.ts:2314

___

### SharedArrayBuffer

• **SharedArrayBuffer**: [`SharedArrayBufferConstructor`](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E.SharedArrayBufferConstructor)

#### Defined in

node_modules/typescript/lib/lib.es2017.sharedmemory.d.ts:22

node_modules/typescript/lib/lib.es2017.sharedmemory.d.ts:40
