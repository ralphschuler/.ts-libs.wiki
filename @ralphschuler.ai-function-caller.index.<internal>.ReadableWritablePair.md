# Interface: ReadableWritablePair\<R, W\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ReadableWritablePair

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |
| `W` | `any` |

## Table of contents

### Properties

- [readable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableWritablePair#readable)
- [writable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableWritablePair#writable)

## Properties

### readable

• **readable**: [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#readablestream)\<`R`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:5

___

### writable

• **writable**: [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#writablestream)\<`W`\>

Provides a convenient, chainable way of piping this readable stream
through a transform stream (or any other { writable, readable }
pair). It simply pipes the stream into the writable side of the
supplied pair, and returns the readable side for further use.

Piping a stream will lock it for the duration of the pipe, preventing
any other consumer from acquiring a reader.

#### Defined in

node_modules/@types/node/stream/web.d.ts:15
