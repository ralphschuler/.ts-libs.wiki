# Interface: ReadableOptions

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).ReadableOptions

## Hierarchy

- [`StreamOptions`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions)\<[`Readable`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.Readable)\>

  ↳ **`ReadableOptions`**

  ↳↳ [`DuplexOptions`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.DuplexOptions)

## Table of contents

### Properties

- [autoDestroy](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions#autodestroy)
- [emitClose](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions#emitclose)
- [encoding](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions#encoding)
- [highWaterMark](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions#highwatermark)
- [objectMode](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions#objectmode)
- [signal](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions#signal)

### Methods

- [construct](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions#construct)
- [destroy](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions#destroy)
- [read](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions#read)

## Properties

### autoDestroy

• `Optional` **autoDestroy**: `boolean`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions).[autoDestroy](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#autodestroy)

#### Defined in

node_modules/@types/node/stream.d.ts:952

___

### emitClose

• `Optional` **emitClose**: `boolean`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions).[emitClose](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#emitclose)

#### Defined in

node_modules/@types/node/stream.d.ts:947

___

### encoding

• `Optional` **encoding**: [`BufferEncoding`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#bufferencoding)

#### Defined in

node_modules/@types/node/stream.d.ts:955

___

### highWaterMark

• `Optional` **highWaterMark**: `number`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions).[highWaterMark](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#highwatermark)

#### Defined in

node_modules/@types/node/stream.d.ts:948

___

### objectMode

• `Optional` **objectMode**: `boolean`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions).[objectMode](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#objectmode)

#### Defined in

node_modules/@types/node/stream.d.ts:949

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#abortsignal)

When provided the corresponding `AbortController` can be used to cancel an asynchronous action.

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions).[signal](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#signal)

#### Defined in

node_modules/@types/node/events.d.ts:456

## Methods

### construct

▸ **construct**(`this`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Readable`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.Readable) |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions).[construct](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#construct)

#### Defined in

node_modules/@types/node/stream.d.ts:950

___

### destroy

▸ **destroy**(`this`, `error`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Readable`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.Readable) |
| `error` | ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error) |
| `callback` | (`error`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Inherited from

[StreamOptions](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions).[destroy](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#destroy)

#### Defined in

node_modules/@types/node/stream.d.ts:951

___

### read

▸ **read**(`this`, `size`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Readable`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.Readable) |
| `size` | `number` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream.d.ts:956
