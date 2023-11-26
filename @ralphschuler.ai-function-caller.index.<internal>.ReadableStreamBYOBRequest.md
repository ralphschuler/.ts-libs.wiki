# Class: ReadableStreamBYOBRequest

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ReadableStreamBYOBRequest

A pull-into request in a [ReadableByteStreamController](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableByteStreamController).

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBRequest#constructor-1)

### Accessors

- [view](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBRequest#view-1)

### Methods

- [respond](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBRequest#respond-1)
- [respondWithNewView](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBRequest#respondwithnewview-1)

## Constructors

### constructor

• **new ReadableStreamBYOBRequest**(): [`ReadableStreamBYOBRequest`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBRequest)

#### Returns

[`ReadableStreamBYOBRequest`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBRequest)

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:287

## Accessors

### view

• `get` **view**(): ``null`` \| [`ArrayBufferView`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ArrayBufferView)

Returns the view for writing in to, or `null` if the BYOB request has already been responded to.

#### Returns

``null`` \| [`ArrayBufferView`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ArrayBufferView)

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:291

## Methods

### respond

▸ **respond**(`bytesWritten`): `void`

Indicates to the associated readable byte stream that `bytesWritten` bytes were written into
[view](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBRequest#view-1), causing the result be surfaced to the consumer.

After this method is called, [view](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBRequest#view-1) will be transferred and no longer
modifiable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `bytesWritten` | `number` |

#### Returns

`void`

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:299

___

### respondWithNewView

▸ **respondWithNewView**(`view`): `void`

Indicates to the associated readable byte stream that instead of writing into
[view](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBRequest#view-1), the underlying byte source is providing a new `ArrayBufferView`,
which will be given to the consumer of the readable byte stream.

After this method is called, `view` will be transferred and no longer modifiable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `view` | [`ArrayBufferView`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ArrayBufferView) |

#### Returns

`void`

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:307
