# Interface: StreamPipeOptions

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).StreamPipeOptions

Options for [piping](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#pipeto-1) a stream.

## Table of contents

### Properties

- [preventAbort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamPipeOptions#preventabort-2)
- [preventCancel](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamPipeOptions#preventcancel-2)
- [preventClose](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamPipeOptions#preventclose-2)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StreamPipeOptions#signal-2)

## Properties

### preventAbort

• `Optional` **preventAbort**: `boolean`

If set to true, [ReadableStream.pipeTo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#pipeto) will not abort the writable stream if the readable stream errors.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:413

___

### preventCancel

• `Optional` **preventCancel**: `boolean`

If set to true, [ReadableStream.pipeTo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#pipeto) will not cancel the readable stream if the writable stream closes
or errors.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:418

___

### preventClose

• `Optional` **preventClose**: `boolean`

If set to true, [ReadableStream.pipeTo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#pipeto) will not close the writable stream if the readable stream closes.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:422

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbortSignal)

Can be set to an [AbortSignal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbortSignal) to allow aborting an ongoing pipe operation via the corresponding
`AbortController`. In this case, the source readable stream will be canceled, and the destination writable stream
aborted, unless the respective options `preventCancel` or `preventAbort` are set.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:428
