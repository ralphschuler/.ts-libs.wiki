# Interface: ReadableStream\<R\>

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).ReadableStream

This Streams API interface represents a readable stream of byte data.

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |

## Table of contents

### Properties

- [locked](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStream#locked)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStream#%5Basynciterator%5D-1)
- [cancel](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStream#cancel)
- [getReader](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStream#getreader)
- [pipeThrough](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStream#pipethrough)
- [pipeTo](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStream#pipeto)
- [tee](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStream#tee)
- [values](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStream#values)

## Properties

### locked

• `Readonly` **locked**: `boolean`

#### Defined in

node_modules/@types/node/stream/web.d.ts:147

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncIterableIterator`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.AsyncIterableIterator)\<`R`\>

#### Returns

[`AsyncIterableIterator`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.AsyncIterableIterator)\<`R`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:155

___

### cancel

▸ **cancel**(`reason?`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `any` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:148

___

### getReader

▸ **getReader**(): [`ReadableStreamDefaultReader`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestreamdefaultreader)\<`R`\>

#### Returns

[`ReadableStreamDefaultReader`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestreamdefaultreader)\<`R`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:149

▸ **getReader**(`options`): [`ReadableStreamBYOBReader`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestreambyobreader)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.mode` | ``"byob"`` |

#### Returns

[`ReadableStreamBYOBReader`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestreambyobreader)

#### Defined in

node_modules/@types/node/stream/web.d.ts:150

___

### pipeThrough

▸ **pipeThrough**\<`T`\>(`transform`, `options?`): [`ReadableStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestream)\<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `transform` | [`ReadableWritablePair`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableWritablePair)\<`T`, `R`\> |
| `options?` | [`StreamPipeOptions`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.StreamPipeOptions) |

#### Returns

[`ReadableStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestream)\<`T`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:151

___

### pipeTo

▸ **pipeTo**(`destination`, `options?`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `destination` | [`WritableStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#writablestream)\<`R`\> |
| `options?` | [`StreamPipeOptions`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.StreamPipeOptions) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:152

___

### tee

▸ **tee**(): [[`ReadableStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestream)\<`R`\>, [`ReadableStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestream)\<`R`\>]

#### Returns

[[`ReadableStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestream)\<`R`\>, [`ReadableStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#readablestream)\<`R`\>]

#### Defined in

node_modules/@types/node/stream/web.d.ts:153

___

### values

▸ **values**(`options?`): [`AsyncIterableIterator`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.AsyncIterableIterator)\<`R`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Object` |
| `options.preventCancel?` | `boolean` |

#### Returns

[`AsyncIterableIterator`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.AsyncIterableIterator)\<`R`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:154
