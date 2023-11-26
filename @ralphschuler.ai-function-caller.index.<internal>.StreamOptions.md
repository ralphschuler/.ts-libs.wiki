# Interface: StreamOptions\<T\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).StreamOptions

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Stream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Stream) |

## Hierarchy

- [`Abortable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.Abortable)

  ↳ **`StreamOptions`**

  ↳↳ [`ReadableOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions)

  ↳↳ [`WritableOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.WritableOptions)

## Table of contents

### Properties

- [autoDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#autodestroy)
- [emitClose](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#emitclose)
- [highWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#highwatermark)
- [objectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#objectmode)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#signal)

### Methods

- [construct](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#construct)
- [destroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamOptions#destroy)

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

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

When provided the corresponding `AbortController` can be used to cancel an asynchronous action.

#### Inherited from

[Abortable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.Abortable).[signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.Abortable#signal)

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
