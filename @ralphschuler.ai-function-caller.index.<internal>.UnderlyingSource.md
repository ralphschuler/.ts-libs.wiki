# Interface: UnderlyingSource\<R\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).UnderlyingSource

An underlying source for constructing a [ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |

## Table of contents

### Properties

- [cancel](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSource#cancel-2)
- [pull](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSource#pull-2)
- [start](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSource#start-2)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnderlyingSource#type-2)

## Properties

### cancel

• `Optional` **cancel**: [`UnderlyingSourceCancelCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingsourcecancelcallback-1)

A function that is called whenever the consumer cancels the stream, via
[stream.cancel()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#cancel-1),
[defaultReader.cancel()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamDefaultReader#cancel-1), or
[byobReader.cancel()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBReader#cancel-1).
It takes as its argument the same value as was passed to those methods by the consumer.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:631

___

### pull

• `Optional` **pull**: [`UnderlyingSourcePullCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingsourcepullcallback-1)\<`R`\>

A function that is called whenever the stream’s internal queue of chunks becomes not full,
i.e. whenever the queue’s desired size becomes positive. Generally, it will be called repeatedly
until the queue reaches its high water mark (i.e. until the desired size becomes non-positive).

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:623

___

### start

• `Optional` **start**: [`UnderlyingSourceStartCallback`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#underlyingsourcestartcallback-1)\<`R`\>

A function that is called immediately during creation of the [ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:617

___

### type

• `Optional` **type**: `undefined`

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:632
