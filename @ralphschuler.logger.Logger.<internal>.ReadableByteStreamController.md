# Interface: ReadableByteStreamController

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).ReadableByteStreamController

## Table of contents

### Properties

- [byobRequest](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableByteStreamController#byobrequest)
- [desiredSize](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableByteStreamController#desiredsize)

### Methods

- [close](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableByteStreamController#close)
- [enqueue](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableByteStreamController#enqueue)
- [error](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableByteStreamController#error)

## Properties

### byobRequest

• `Readonly` **byobRequest**: `undefined`

#### Defined in

node_modules/@types/node/stream/web.d.ts:177

___

### desiredSize

• `Readonly` **desiredSize**: ``null`` \| `number`

#### Defined in

node_modules/@types/node/stream/web.d.ts:178

## Methods

### close

▸ **close**(): `void`

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream/web.d.ts:179

___

### enqueue

▸ **enqueue**(`chunk`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chunk` | [`ArrayBufferView`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ArrayBufferView) |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream/web.d.ts:180

___

### error

▸ **error**(`error?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `error?` | `any` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream/web.d.ts:181
