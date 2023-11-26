# Interface: FinishedOptions

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[internal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal).FinishedOptions

## Hierarchy

- [`Abortable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.Abortable)

  ↳ **`FinishedOptions`**

## Table of contents

### Properties

- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.FinishedOptions#error)
- [readable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.FinishedOptions#readable)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.FinishedOptions#signal)
- [writable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.internal.FinishedOptions#writable)

## Properties

### error

• `Optional` **error**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:1384

___

### readable

• `Optional` **readable**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:1385

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

When provided the corresponding `AbortController` can be used to cancel an asynchronous action.

#### Inherited from

[Abortable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.Abortable).[signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.Abortable#signal)

#### Defined in

node_modules/@types/node/events.d.ts:456

___

### writable

• `Optional` **writable**: `boolean`

#### Defined in

node_modules/@types/node/stream.d.ts:1386
