# Class: BinarySerializer

[@ralphschuler/binary-serializer](../wiki/@ralphschuler.binary-serializer).BinarySerializer

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.binary-serializer.BinarySerializer#constructor)

### Properties

- [buffer](../wiki/@ralphschuler.binary-serializer.BinarySerializer#buffer)
- [offset](../wiki/@ralphschuler.binary-serializer.BinarySerializer#offset)
- [schema](../wiki/@ralphschuler.binary-serializer.BinarySerializer#schema)

### Methods

- [calculateBufferSize](../wiki/@ralphschuler.binary-serializer.BinarySerializer#calculatebuffersize)
- [deserialize](../wiki/@ralphschuler.binary-serializer.BinarySerializer#deserialize)
- [deserializeValue](../wiki/@ralphschuler.binary-serializer.BinarySerializer#deserializevalue)
- [getBuffer](../wiki/@ralphschuler.binary-serializer.BinarySerializer#getbuffer)
- [serialize](../wiki/@ralphschuler.binary-serializer.BinarySerializer#serialize)
- [serializeValue](../wiki/@ralphschuler.binary-serializer.BinarySerializer#serializevalue)
- [setBuffer](../wiki/@ralphschuler.binary-serializer.BinarySerializer#setbuffer)

## Constructors

### constructor

• **new BinarySerializer**(`schema`): [`BinarySerializer`](../wiki/@ralphschuler.binary-serializer.BinarySerializer)

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | `Object` |

#### Returns

[`BinarySerializer`](../wiki/@ralphschuler.binary-serializer.BinarySerializer)

#### Defined in

[packages/binary-serializer/src/index.ts:77](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L77)

## Properties

### buffer

• `Private` **buffer**: [`Buffer`](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#buffer)

#### Defined in

[packages/binary-serializer/src/index.ts:73](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L73)

___

### offset

• `Private` **offset**: `number`

#### Defined in

[packages/binary-serializer/src/index.ts:74](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L74)

___

### schema

• `Private` **schema**: `Object`

#### Index signature

▪ [key: `string`]: [`DataType`](../wiki/@ralphschuler.binary-serializer#datatype)

#### Defined in

[packages/binary-serializer/src/index.ts:75](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L75)

## Methods

### calculateBufferSize

▸ **calculateBufferSize**(`schema`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | `Object` |

#### Returns

`number`

#### Defined in

[packages/binary-serializer/src/index.ts:84](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L84)

___

### deserialize

▸ **deserialize**(`schema`): `any`

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | `Object` |

#### Returns

`any`

#### Defined in

[packages/binary-serializer/src/index.ts:161](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L161)

___

### deserializeValue

▸ **deserializeValue**(`type`): `any`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`DataType`](../wiki/@ralphschuler.binary-serializer#datatype) |

#### Returns

`any`

#### Defined in

[packages/binary-serializer/src/index.ts:134](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L134)

___

### getBuffer

▸ **getBuffer**(): [`Buffer`](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#buffer)

#### Returns

[`Buffer`](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#buffer)

#### Defined in

[packages/binary-serializer/src/index.ts:169](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L169)

___

### serialize

▸ **serialize**(`data`, `schema`): [`BinarySerializer`](../wiki/@ralphschuler.binary-serializer.BinarySerializer)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |
| `schema` | `Object` |

#### Returns

[`BinarySerializer`](../wiki/@ralphschuler.binary-serializer.BinarySerializer)

#### Defined in

[packages/binary-serializer/src/index.ts:127](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L127)

___

### serializeValue

▸ **serializeValue**(`value`, `type`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `any` |
| `type` | [`DataType`](../wiki/@ralphschuler.binary-serializer#datatype) |

#### Returns

`void`

#### Defined in

[packages/binary-serializer/src/index.ts:106](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L106)

___

### setBuffer

▸ **setBuffer**(`buffer`): [`BinarySerializer`](../wiki/@ralphschuler.binary-serializer.BinarySerializer)

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | [`Buffer`](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E#buffer) |

#### Returns

[`BinarySerializer`](../wiki/@ralphschuler.binary-serializer.BinarySerializer)

#### Defined in

[packages/binary-serializer/src/index.ts:173](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L173)
