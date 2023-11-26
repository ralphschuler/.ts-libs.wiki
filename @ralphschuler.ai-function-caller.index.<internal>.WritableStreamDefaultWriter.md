# Interface: WritableStreamDefaultWriter\<W\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).WritableStreamDefaultWriter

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

- [closed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStreamDefaultWriter#closed-2)
- [desiredSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStreamDefaultWriter#desiredsize-2)
- [ready](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStreamDefaultWriter#ready-2)

### Methods

- [abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStreamDefaultWriter#abort-2)
- [close](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStreamDefaultWriter#close-2)
- [releaseLock](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStreamDefaultWriter#releaselock-2)
- [write](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStreamDefaultWriter#write-2)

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
