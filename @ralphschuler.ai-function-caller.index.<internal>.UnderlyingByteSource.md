# Interface: UnderlyingByteSource

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).UnderlyingByteSource

An underlying byte source for constructing a [ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).

## Table of contents

### Properties

- [autoAllocateChunkSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingByteSource#autoallocatechunksize-2)
- [cancel](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingByteSource#cancel-2)
- [pull](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingByteSource#pull-2)
- [start](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingByteSource#start-2)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingByteSource#type-2)

## Properties

### autoAllocateChunkSize

• `Optional` **autoAllocateChunkSize**: `number`

Can be set to a positive integer to cause the implementation to automatically allocate buffers for the
underlying source code to write into. In this case, when a consumer is using a default reader, the stream
implementation will automatically allocate an ArrayBuffer of the given size, so that
[controller.byobRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableByteStreamController#byobrequest-1) is always present,
as if the consumer was using a BYOB reader.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:543

___

### cancel

• `Optional` **cancel**: [`UnderlyingSourceCancelCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingsourcecancelcallback-1)

{@inheritDoc UnderlyingSource.cancel}

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:527

___

### pull

• `Optional` **pull**: [`UnderlyingByteSourcePullCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingbytesourcepullcallback-1)

{@inheritDoc UnderlyingSource.pull}

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:523

___

### start

• `Optional` **start**: [`UnderlyingByteSourceStartCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingbytesourcestartcallback-1)

{@inheritDoc UnderlyingSource.start}

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:519

___

### type

• **type**: ``"bytes"``

Can be set to "bytes" to signal that the constructed [ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream) is a readable byte stream.
This ensures that the resulting [ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream) will successfully be able to vend BYOB readers via its
ReadableStream.(getReader:1) | getReader() method.
It also affects the controller argument passed to the [()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingByteSource#start-2)
and [()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingByteSource#pull-2) methods.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:535
