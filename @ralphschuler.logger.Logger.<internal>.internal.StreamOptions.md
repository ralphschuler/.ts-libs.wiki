# Interface: StreamOptions\<T\>

[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).[internal](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal).StreamOptions

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Stream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.Stream) |

## Hierarchy

- [`Abortable`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.EventEmitter.Abortable)

  ↳ **`StreamOptions`**

  ↳↳ [`ReadableOptions`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableOptions)

  ↳↳ [`WritableOptions`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.WritableOptions)

## Table of contents

### Properties

- [autoDestroy](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#autodestroy)
- [emitClose](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#emitclose)
- [highWaterMark](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#highwatermark)
- [objectMode](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#objectmode)
- [signal](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#signal)

### Methods

- [construct](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#construct)
- [destroy](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions#destroy)

## Properties

### autoDestroy

• `Optional` **autoDestroy**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:952

___

### emitClose

• `Optional` **emitClose**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:947

___

### highWaterMark

• `Optional` **highWaterMark**: `number`

#### Defined in

node_modules/@types/node/stream.d.ts:948

___

### objectMode

• `Optional` **objectMode**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:949

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#abortsignal)

When provided the corresponding `AbortController` can be used to cancel an asynchronous action.

#### Inherited from

[Abortable](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.EventEmitter.Abortable).[signal](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.EventEmitter.Abortable#signal)

#### Defined in

node_modules/@types/node/events.d.ts:456

## Methods

### construct

▸ **construct**(`this`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `T` |
| `callback` | (`error?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream.d.ts:950

___

### destroy

▸ **destroy**(`this`, `error`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `T` |
| `error` | ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error) |
| `callback` | (`error`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream.d.ts:951
