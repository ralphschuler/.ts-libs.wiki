# Interface: UnderlyingSink\<W\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).UnderlyingSink

An underlying sink for constructing a [WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).

## Type parameters

| Name | Type |
| :------ | :------ |
| `W` | `any` |

## Table of contents

### Properties

- [abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSink#abort-2)
- [close](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSink#close-2)
- [start](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSink#start-2)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSink#type-2)
- [write](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSink#write-2)

## Properties

### abort

• `Optional` **abort**: [`UnderlyingSinkAbortCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingsinkabortcallback-1)

A function that is called after the producer signals, via [stream.abort()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#abort-1) or
[writer.abort()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStreamDefaultWriter#abort-1), that they wish to abort the stream. It takes as its
argument the same value as was passed to those methods by the producer.

Writable streams can additionally be aborted under certain conditions during piping; see the definition of the
[pipeTo()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#pipeto-1) method for more details.

This function can clean up any held resources, much like [()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSink#close-2), but perhaps with
some custom handling.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:592

___

### close

• `Optional` **close**: [`UnderlyingSinkCloseCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingsinkclosecallback-1)

A function that is called after the producer signals, via
[writer.close()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStreamDefaultWriter#close-1), that they are done writing chunks to the stream, and
subsequently all queued-up writes have successfully completed.

This function can perform any actions necessary to finalize or flush writes to the underlying sink, and release
access to any held resources.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:580

___

### start

• `Optional` **start**: [`UnderlyingSinkStartCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingsinkstartcallback-1)

A function that is called immediately during creation of the [WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:561

___

### type

• `Optional` **type**: `undefined`

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:593

___

### write

• `Optional` **write**: [`UnderlyingSinkWriteCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingsinkwritecallback-1)\<`W`\>

A function that is called when a new chunk of data is ready to be written to the underlying sink. The stream
implementation guarantees that this function will be called only after previous writes have succeeded, and never
before [()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSink#start-2) has succeeded or after [()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSink#close-2) or
[()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSink#abort-2) have been called.

This function is used to actually send the data to the resource presented by the underlying sink, for example by
calling a lower-level API.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:571
