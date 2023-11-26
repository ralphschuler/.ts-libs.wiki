# Interface: EventEmitterReferencingAsyncResource

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).EventEmitterReferencingAsyncResource

The class `AsyncResource` is designed to be extended by the embedder's async
resources. Using this, users can easily trigger the lifetime events of their
own resources.

The `init` hook will trigger when an `AsyncResource` is instantiated.

The following is an overview of the `AsyncResource` API.

```js
import { AsyncResource, executionAsyncId } from 'node:async_hooks';

// AsyncResource() is meant to be extended. Instantiating a
// new AsyncResource() also triggers init. If triggerAsyncId is omitted then
// async_hook.executionAsyncId() is used.
const asyncResource = new AsyncResource(
  type, { triggerAsyncId: executionAsyncId(), requireManualDestroy: false },
);

// Run a function in the execution context of the resource. This will
// * establish the context of the resource
// * trigger the AsyncHooks before callbacks
// * call the provided function `fn` with the supplied arguments
// * trigger the AsyncHooks after callbacks
// * restore the original execution context
asyncResource.runInAsyncScope(fn, thisArg, ...args);

// Call AsyncHooks destroy callbacks.
asyncResource.emitDestroy();

// Return the unique ID assigned to the AsyncResource instance.
asyncResource.asyncId();

// Return the trigger ID for the AsyncResource instance.
asyncResource.triggerAsyncId();
```

## Hierarchy

- [`AsyncResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource)

  ↳ **`EventEmitterReferencingAsyncResource`**

## Table of contents

### Properties

- [eventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterReferencingAsyncResource#eventemitter)

### Methods

- [asyncId](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterReferencingAsyncResource#asyncid)
- [bind](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterReferencingAsyncResource#bind)
- [emitDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterReferencingAsyncResource#emitdestroy)
- [runInAsyncScope](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterReferencingAsyncResource#runinasyncscope)
- [triggerAsyncId](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterReferencingAsyncResource#triggerasyncid)

## Properties

### eventEmitter

• `Readonly` **eventEmitter**: [`EventEmitterAsyncResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterAsyncResource)

#### Defined in

node_modules/@types/node/events.d.ts:460

## Methods

### asyncId

▸ **asyncId**(): `number`

#### Returns

`number`

The unique `asyncId` assigned to the resource.

#### Inherited from

[AsyncResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource).[asyncId](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource#asyncid)

#### Defined in

node_modules/@types/node/async_hooks.d.ts:315

___

### bind

▸ **bind**\<`Func`\>(`fn`): `Func`

Binds the given function to execute to this `AsyncResource`'s scope.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Func` | extends (...`args`: `any`[]) => `any` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | `Func` | The function to bind to the current `AsyncResource`. |

#### Returns

`Func`

**`Since`**

v14.8.0, v12.19.0

#### Inherited from

[AsyncResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource).[bind](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource#bind)

#### Defined in

node_modules/@types/node/async_hooks.d.ts:288

___

### emitDestroy

▸ **emitDestroy**(): [`EventEmitterReferencingAsyncResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterReferencingAsyncResource)

Call all `destroy` hooks. This should only ever be called once. An error will
be thrown if it is called more than once. This **must** be manually called. If
the resource is left to be collected by the GC then the `destroy` hooks will
never be called.

#### Returns

[`EventEmitterReferencingAsyncResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterReferencingAsyncResource)

A reference to `asyncResource`.

#### Inherited from

[AsyncResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource).[emitDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource#emitdestroy)

#### Defined in

node_modules/@types/node/async_hooks.d.ts:311

___

### runInAsyncScope

▸ **runInAsyncScope**\<`This`, `Result`\>(`fn`, `thisArg?`, `...args`): `Result`

Call the provided function with the provided arguments in the execution context
of the async resource. This will establish the context, trigger the AsyncHooks
before callbacks, call the function, trigger the AsyncHooks after callbacks, and
then restore the original execution context.

#### Type parameters

| Name |
| :------ |
| `This` |
| `Result` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fn` | (`this`: `This`, ...`args`: `any`[]) => `Result` | The function to call in the execution context of this async resource. |
| `thisArg?` | `This` | The receiver to be used for the function call. |
| `...args` | `any`[] | Optional arguments to pass to the function. |

#### Returns

`Result`

**`Since`**

v9.6.0

#### Inherited from

[AsyncResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource).[runInAsyncScope](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource#runinasyncscope)

#### Defined in

node_modules/@types/node/async_hooks.d.ts:299

___

### triggerAsyncId

▸ **triggerAsyncId**(): `number`

#### Returns

`number`

The same `triggerAsyncId` that is passed to the `AsyncResource` constructor.

#### Inherited from

[AsyncResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource).[triggerAsyncId](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResource#triggerasyncid)

#### Defined in

node_modules/@types/node/async_hooks.d.ts:319
