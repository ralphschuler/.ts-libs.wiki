# Interface: ReadableByteStreamController

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ReadableByteStreamController

## Table of contents

### Properties

- [byobRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableByteStreamController#byobrequest-2)
- [desiredSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableByteStreamController#desiredsize-2)

### Methods

- [close](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableByteStreamController#close-2)
- [enqueue](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableByteStreamController#enqueue-2)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableByteStreamController#error-2)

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
| `chunk` | [`ArrayBufferView`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ArrayBufferView) |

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
