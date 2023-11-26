# Interface: ArrayOptions

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ArrayOptions

## Table of contents

### Properties

- [concurrency](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ArrayOptions#concurrency)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ArrayOptions#signal)

## Properties

### concurrency

• `Optional` **concurrency**: `number`

the maximum concurrent invocations of `fn` to call on the stream at once. **Default: 1**.

#### Defined in

node_modules/@types/node/stream.d.ts:45

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

allows destroying the stream if the signal is aborted.

#### Defined in

node_modules/@types/node/stream.d.ts:47
