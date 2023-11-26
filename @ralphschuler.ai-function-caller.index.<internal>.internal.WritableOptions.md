# Interface: WritableOptions

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[internal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal).WritableOptions

## Hierarchy

- [`StreamOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions)\<[`Writable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.Writable)\>

  ↳ **`WritableOptions`**

  ↳↳ [`DuplexOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.DuplexOptions)

## Table of contents

### Properties

- [autoDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#autodestroy)
- [decodeStrings](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#decodestrings)
- [defaultEncoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#defaultencoding)
- [emitClose](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#emitclose)
- [highWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#highwatermark)
- [objectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#objectmode)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#signal)

### Methods

- [construct](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#construct)
- [destroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#destroy)
- [final](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#final)
- [write](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#write)
- [writev](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions#writev)

## Properties

### autoDestroy

• `Optional` **autoDestroy**: `boolean`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions).[autoDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#autodestroy)

#### Defined in

node_modules/@types/node/stream.d.ts:952

___

### decodeStrings

• `Optional` **decodeStrings**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:979

___

### defaultEncoding

• `Optional` **defaultEncoding**: [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding)

#### Defined in

node_modules/@types/node/stream.d.ts:980

___

### emitClose

• `Optional` **emitClose**: `boolean`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions).[emitClose](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#emitclose)

#### Defined in

node_modules/@types/node/stream.d.ts:947

___

### highWaterMark

• `Optional` **highWaterMark**: `number`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions).[highWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#highwatermark)

#### Defined in

node_modules/@types/node/stream.d.ts:948

___

### objectMode

• `Optional` **objectMode**: `boolean`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions).[objectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#objectmode)

#### Defined in

node_modules/@types/node/stream.d.ts:949

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

When provided the corresponding `AbortController` can be used to cancel an asynchronous action.

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions).[signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#signal)

#### Defined in

node_modules/@types/node/events.d.ts:456

## Methods

### construct

▸ **construct**(`this`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Writable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.Writable) |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions).[construct](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#construct)

#### Defined in

node_modules/@types/node/stream.d.ts:950

___

### destroy

▸ **destroy**(`this`, `error`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Writable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.Writable) |
| `error` | ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error) |
| `callback` | (`error`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions).[destroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#destroy)

#### Defined in

node_modules/@types/node/stream.d.ts:951

___

### final

▸ **final**(`this`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Writable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.Writable) |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream.d.ts:995

___

### write

▸ **write**(`this`, `chunk`, `encoding`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Writable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.Writable) |
| `chunk` | `any` |
| `encoding` | [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding) |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream.d.ts:981

___

### writev

▸ **writev**(`this`, `chunks`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Writable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.Writable) |
| `chunks` | \{ `chunk`: `any` ; `encoding`: [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding)  }[] |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream.d.ts:987
