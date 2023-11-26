# Interface: EventEmitterAsyncResourceOptions

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).EventEmitterAsyncResourceOptions

## Hierarchy

- [`AsyncResourceOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResourceOptions)

- [`EventEmitterOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitterOptions)

  ↳ **`EventEmitterAsyncResourceOptions`**

## Table of contents

### Properties

- [captureRejections](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterAsyncResourceOptions#capturerejections)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterAsyncResourceOptions#name)
- [requireManualDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterAsyncResourceOptions#requiremanualdestroy)
- [triggerAsyncId](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter.EventEmitterAsyncResourceOptions#triggerasyncid)

## Properties

### captureRejections

• `Optional` **captureRejections**: `boolean`

Enables automatic capturing of promise rejection.

#### Inherited from

[EventEmitterOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitterOptions).[captureRejections](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitterOptions#capturerejections)

#### Defined in

node_modules/@types/node/events.d.ts:76

___

### name

• `Optional` **name**: `string`

The type of async event, this is required when instantiating `EventEmitterAsyncResource`
directly rather than as a child class.

**`Default`**

```ts
new.target.name if instantiated as a child class.
```

#### Defined in

node_modules/@types/node/events.d.ts:469

___

### requireManualDestroy

• `Optional` **requireManualDestroy**: `boolean`

Disables automatic `emitDestroy` when the object is garbage collected.
This usually does not need to be set (even if `emitDestroy` is called
manually), unless the resource's `asyncId` is retrieved and the
sensitive API's `emitDestroy` is called with it.

**`Default`**

```ts
false
```

#### Inherited from

[AsyncResourceOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResourceOptions).[requireManualDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResourceOptions#requiremanualdestroy)

#### Defined in

node_modules/@types/node/async_hooks.d.ts:222

___

### triggerAsyncId

• `Optional` **triggerAsyncId**: `number`

The ID of the execution context that created this async event.

**`Default`**

```ts
executionAsyncId()
```

#### Inherited from

[AsyncResourceOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResourceOptions).[triggerAsyncId](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncResourceOptions#triggerasyncid)

#### Defined in

node_modules/@types/node/async_hooks.d.ts:214
