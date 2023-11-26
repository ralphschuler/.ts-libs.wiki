# Interface: WritableStreamDefaultWriter\<W\>

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).WritableStreamDefaultWriter

This Streams API interface is the object returned by
WritableStream.getWriter() and once created locks the < writer to the
WritableStream ensuring that no other streams can write to the underlying
sink.

## Type parameters

| Name | Type |
| :------ | :------ |
| `W` | `any` |

## Table of contents

### Properties

- [closed](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStreamDefaultWriter#closed)
- [desiredSize](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStreamDefaultWriter#desiredsize)
- [ready](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStreamDefaultWriter#ready)

### Methods

- [abort](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStreamDefaultWriter#abort)
- [close](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStreamDefaultWriter#close)
- [releaseLock](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStreamDefaultWriter#releaselock)
- [write](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WritableStreamDefaultWriter#write)

## Properties

### closed

• `Readonly` **closed**: `Promise`\<`undefined`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:248

___

### desiredSize

• `Readonly` **desiredSize**: ``null`` \| `number`

#### Defined in

node_modules/@types/node/stream/web.d.ts:249

___

### ready

• `Readonly` **ready**: `Promise`\<`undefined`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:250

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

node_modules/@types/node/stream/web.d.ts:251

___

### close

▸ **close**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:252

___

### releaseLock

▸ **releaseLock**(): `void`

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream/web.d.ts:253

___

### write

▸ **write**(`chunk?`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `chunk?` | `W` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:254
