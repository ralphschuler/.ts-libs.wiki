# Interface: WritableStream\<W\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).WritableStream

This Streams API interface provides a standard abstraction for writing
streaming data to a destination, known as a sink. This object comes with
built-in back pressure and queuing.

## Type parameters

| Name | Type |
| :------ | :------ |
| `W` | `any` |

## Table of contents

### Properties

- [locked](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#locked-2)

### Methods

- [abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#abort-2)
- [close](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#close-2)
- [getWriter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#getwriter-2)

## Properties

### locked

• `Readonly` **locked**: `boolean`

#### Defined in

node_modules/@types/node/stream/web.d.ts:232

## Methods

### abort

▸ **abort**(`reason?`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `any` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:233

___

### close

▸ **close**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:234

___

### getWriter

▸ **getWriter**(): [`WritableStreamDefaultWriter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#writablestreamdefaultwriter)\<`W`\>

#### Returns

[`WritableStreamDefaultWriter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#writablestreamdefaultwriter)\<`W`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:235
