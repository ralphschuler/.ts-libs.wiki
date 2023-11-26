# Interface: ReadableWritablePair\<R, W\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ReadableWritablePair

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |
| `W` | `any` |

## Table of contents

### Properties

- [readable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableWritablePair#readable)
- [writable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableWritablePair#writable)

## Properties

### readable

• **readable**: [`ReadableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestream)\<`R`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1654

___

### writable

• **writable**: [`WritableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#writablestream)\<`W`\>

Provides a convenient, chainable way of piping this readable stream through a transform stream (or any other { writable, readable } pair). It simply pipes the stream into the writable side of the supplied pair, and returns the readable side for further use.

Piping a stream will lock it for the duration of the pipe, preventing any other consumer from acquiring a reader.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1660
