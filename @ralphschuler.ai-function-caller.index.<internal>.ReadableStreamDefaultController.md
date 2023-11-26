# Interface: ReadableStreamDefaultController\<R\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ReadableStreamDefaultController

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |

## Table of contents

### Properties

- [desiredSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamDefaultController#desiredsize-2)

### Methods

- [close](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamDefaultController#close-2)
- [enqueue](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamDefaultController#enqueue-2)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamDefaultController#error-2)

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
