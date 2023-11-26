# Module: @ralphschuler/binary-serializer

## Table of contents

### Modules

- [\<internal\>](../wiki/@ralphschuler.binary-serializer.%3Cinternal%3E)

### Classes

- [BinarySerializer](../wiki/@ralphschuler.binary-serializer.BinarySerializer)

### Type Aliases

- [BasicDataType](../wiki/@ralphschuler.binary-serializer#basicdatatype)
- [DataType](../wiki/@ralphschuler.binary-serializer#datatype)

### Functions

- [AsArray](../wiki/@ralphschuler.binary-serializer#asarray)
- [AsBoolean](../wiki/@ralphschuler.binary-serializer#asboolean)
- [AsNumber](../wiki/@ralphschuler.binary-serializer#asnumber)
- [AsString](../wiki/@ralphschuler.binary-serializer#asstring)
- [Serializable](../wiki/@ralphschuler.binary-serializer#serializable)
- [Serialized](../wiki/@ralphschuler.binary-serializer#serialized)

## Type Aliases

### BasicDataType

Ƭ **BasicDataType**: ``"number"`` \| ``"boolean"``

#### Defined in

[packages/binary-serializer/src/index.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L4)

___

### DataType

Ƭ **DataType**: [`BasicDataType`](../wiki/@ralphschuler.binary-serializer#basicdatatype) \| \{ `length`: `number` ; `type`: ``"string"``  } \| \{ `itemCount`: `number` ; `itemType`: [`DataType`](../wiki/@ralphschuler.binary-serializer#datatype) ; `type`: ``"array"``  } \| \{ `class`: `Function` ; `type`: ``"Serialized"``  }

#### Defined in

[packages/binary-serializer/src/index.ts:5](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L5)

## Functions

### AsArray

▸ **AsArray**(`itemType`, `itemCount`): (`target`: `any`, `propertyKey`: `string`) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `itemType` | `Function` \| [`DataType`](../wiki/@ralphschuler.binary-serializer#datatype) |
| `itemCount` | `number` |

#### Returns

`fn`

▸ (`target`, `propertyKey`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `propertyKey` | `string` |

##### Returns

`void`

#### Defined in

[packages/binary-serializer/src/index.ts:56](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L56)

___

### AsBoolean

▸ **AsBoolean**(`target`, `propertyKey`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `propertyKey` | `string` |

#### Returns

`void`

#### Defined in

[packages/binary-serializer/src/index.ts:46](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L46)

___

### AsNumber

▸ **AsNumber**(`target`, `propertyKey`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `propertyKey` | `string` |

#### Returns

`void`

#### Defined in

[packages/binary-serializer/src/index.ts:42](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L42)

___

### AsString

▸ **AsString**(`length`): (`target`: `any`, `propertyKey`: `string`) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`fn`

▸ (`target`, `propertyKey`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `propertyKey` | `string` |

##### Returns

`void`

#### Defined in

[packages/binary-serializer/src/index.ts:50](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L50)

___

### Serializable

▸ **Serializable**(`target`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `Function` |

#### Returns

`void`

#### Defined in

[packages/binary-serializer/src/index.ts:17](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L17)

___

### Serialized

▸ **Serialized**(`target`, `propertyKey`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `propertyKey` | `string` |

#### Returns

`void`

#### Defined in

[packages/binary-serializer/src/index.ts:35](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/binary-serializer/src/index.ts#L35)
