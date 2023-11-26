# Interface: WritableStream\<W\>

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).WritableStream

This Streams API interface provides a standard abstraction for writing
streaming data to a destination, known as a sink. This object comes with
built-in back pressure and queuing.

## Type parameters

| Name | Type |
| :------ | :------ |
| `W` | `any` |

## Table of contents

### Properties

- [locked](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStream#locked)

### Methods

- [abort](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStream#abort)
- [close](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStream#close)
- [getWriter](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStream#getwriter)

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

▸ **getWriter**(): [`WritableStreamDefaultWriter`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#writablestreamdefaultwriter)\<`W`\>

#### Returns

[`WritableStreamDefaultWriter`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#writablestreamdefaultwriter)\<`W`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:235
