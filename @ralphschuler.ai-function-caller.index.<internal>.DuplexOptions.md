# Interface: DuplexOptions

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).DuplexOptions

## Hierarchy

- [`ReadableOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions)

- [`WritableOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions)

  ↳ **`DuplexOptions`**

  ↳↳ [`TransformOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.TransformOptions)

## Table of contents

### Properties

- [allowHalfOpen](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#allowhalfopen)
- [autoDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#autodestroy)
- [decodeStrings](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#decodestrings)
- [defaultEncoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#defaultencoding)
- [emitClose](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#emitclose)
- [encoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#encoding)
- [highWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#highwatermark)
- [objectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#objectmode)
- [readableHighWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#readablehighwatermark)
- [readableObjectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#readableobjectmode)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#signal)
- [writableCorked](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#writablecorked)
- [writableHighWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#writablehighwatermark)
- [writableObjectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#writableobjectmode)

### Methods

- [construct](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#construct)
- [destroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#destroy)
- [final](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#final)
- [read](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#read)
- [write](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#write)
- [writev](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions#writev)

## Properties

### allowHalfOpen

• `Optional` **allowHalfOpen**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:1018

___

### autoDestroy

• `Optional` **autoDestroy**: `boolean`

#### Inherited from

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[autoDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#autodestroy)

#### Defined in

node_modules/@types/node/stream.d.ts:952

___

### decodeStrings

• `Optional` **decodeStrings**: `boolean`

#### Inherited from

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[decodeStrings](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#decodestrings)

#### Defined in

node_modules/@types/node/stream.d.ts:979

___

### defaultEncoding

• `Optional` **defaultEncoding**: [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding)

#### Inherited from

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[defaultEncoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#defaultencoding)

#### Defined in

node_modules/@types/node/stream.d.ts:980

___

### emitClose

• `Optional` **emitClose**: `boolean`

#### Inherited from

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[emitClose](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#emitclose)

#### Defined in

node_modules/@types/node/stream.d.ts:947

___

### encoding

• `Optional` **encoding**: [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding)

#### Inherited from

[ReadableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions).[encoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#encoding)

#### Defined in

node_modules/@types/node/stream.d.ts:955

___

### highWaterMark

• `Optional` **highWaterMark**: `number`

#### Inherited from

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[highWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#highwatermark)

#### Defined in

node_modules/@types/node/stream.d.ts:948

___

### objectMode

• `Optional` **objectMode**: `boolean`

#### Inherited from

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[objectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#objectmode)

#### Defined in

node_modules/@types/node/stream.d.ts:949

___

### readableHighWaterMark

• `Optional` **readableHighWaterMark**: `number`

#### Defined in

node_modules/@types/node/stream.d.ts:1021

___

### readableObjectMode

• `Optional` **readableObjectMode**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:1019

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

When provided the corresponding `AbortController` can be used to cancel an asynchronous action.

#### Inherited from

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#signal)

#### Defined in

node_modules/@types/node/events.d.ts:456

___

### writableCorked

• `Optional` **writableCorked**: `number`

#### Defined in

node_modules/@types/node/stream.d.ts:1023

___

### writableHighWaterMark

• `Optional` **writableHighWaterMark**: `number`

#### Defined in

node_modules/@types/node/stream.d.ts:1022

___

### writableObjectMode

• `Optional` **writableObjectMode**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:1020

## Methods

### construct

▸ **construct**(`this`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Duplex`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Duplex) |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Overrides

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[construct](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#construct)

#### Defined in

node_modules/@types/node/stream.d.ts:1024

___

### destroy

▸ **destroy**(`this`, `error`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Duplex`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Duplex) |
| `error` | ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error) |
| `callback` | (`error`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Overrides

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[destroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#destroy)

#### Defined in

node_modules/@types/node/stream.d.ts:1036

___

### final

▸ **final**(`this`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Duplex`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Duplex) |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Overrides

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[final](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#final)

#### Defined in

node_modules/@types/node/stream.d.ts:1035

___

### read

▸ **read**(`this`, `size`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Duplex`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Duplex) |
| `size` | `number` |

#### Returns

`void`

#### Overrides

[ReadableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions).[read](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#read)

#### Defined in

node_modules/@types/node/stream.d.ts:1025

___

### write

▸ **write**(`this`, `chunk`, `encoding`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Duplex`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Duplex) |
| `chunk` | `any` |
| `encoding` | [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding) |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Overrides

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[write](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#write)

#### Defined in

node_modules/@types/node/stream.d.ts:1026

___

### writev

▸ **writev**(`this`, `chunks`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Duplex`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Duplex) |
| `chunks` | \{ `chunk`: `any` ; `encoding`: [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding)  }[] |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Overrides

[WritableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions).[writev](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#writev)

#### Defined in

node_modules/@types/node/stream.d.ts:1027
