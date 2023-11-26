# Interface: ReadableStream\<R\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ReadableStream

This Streams API interface represents a readable stream of byte data. The Fetch API offers a concrete instance of a ReadableStream through the body property of a Response object.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStream)

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |

## Table of contents

### Properties

- [locked](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStream#locked)

### Methods

- [cancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStream#cancel)
- [getReader](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStream#getreader)
- [pipeThrough](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStream#pipethrough)
- [pipeTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStream#pipeto)
- [tee](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStream#tee)

## Properties

### locked

• `Readonly` **locked**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStream/locked)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18491

## Methods

### cancel

▸ **cancel**(`reason?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStream/cancel)

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `any` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18493

___

### getReader

▸ **getReader**(`options`): [`ReadableStreamBYOBReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreambyobreader)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStream/getReader)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.mode` | ``"byob"`` |

#### Returns

[`ReadableStreamBYOBReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreambyobreader)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18495

▸ **getReader**(): [`ReadableStreamDefaultReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamdefaultreader)\<`R`\>

#### Returns

[`ReadableStreamDefaultReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamdefaultreader)\<`R`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18496

▸ **getReader**(`options?`): [`ReadableStreamReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamreader)\<`R`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ReadableStreamGetReaderOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamGetReaderOptions) |

#### Returns

[`ReadableStreamReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamreader)\<`R`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18497

___

### pipeThrough

▸ **pipeThrough**\<`T`\>(`transform`, `options?`): [`ReadableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestream)\<`T`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStream/pipeThrough)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `transform` | [`ReadableWritablePair`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableWritablePair)\<`T`, `R`\> |
| `options?` | [`StreamPipeOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StreamPipeOptions) |

#### Returns

[`ReadableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestream)\<`T`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18499

___

### pipeTo

▸ **pipeTo**(`destination`, `options?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStream/pipeTo)

#### Parameters

| Name | Type |
| :------ | :------ |
| `destination` | [`WritableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#writablestream)\<`R`\> |
| `options?` | [`StreamPipeOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StreamPipeOptions) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18501

___

### tee

▸ **tee**(): [[`ReadableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestream)\<`R`\>, [`ReadableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestream)\<`R`\>]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStream/tee)

#### Returns

[[`ReadableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestream)\<`R`\>, [`ReadableStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestream)\<`R`\>]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18503
