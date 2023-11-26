# Interface: ReadableStreamDefaultController\<R\>

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).ReadableStreamDefaultController

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |

## Table of contents

### Properties

- [desiredSize](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStreamDefaultController#desiredsize)

### Methods

- [close](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStreamDefaultController#close)
- [enqueue](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStreamDefaultController#enqueue)
- [error](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ReadableStreamDefaultController#error)

## Properties

### desiredSize

• `Readonly` **desiredSize**: ``null`` \| `number`

#### Defined in

node_modules/@types/node/stream/web.d.ts:188

## Methods

### close

▸ **close**(): `void`

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream/web.d.ts:189

___

### enqueue

▸ **enqueue**(`chunk?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chunk?` | `R` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream/web.d.ts:190

___

### error

▸ **error**(`e?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `e?` | `any` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream/web.d.ts:191
