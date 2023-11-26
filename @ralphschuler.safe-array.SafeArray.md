# Class: SafeArray\<T\>

[@ralphschuler/safe-array](../wiki/@ralphschuler.safe-array).SafeArray

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.safe-array.SafeArray#constructor)

### Properties

- [addQueue](../wiki/@ralphschuler.safe-array.SafeArray#addqueue)
- [array](../wiki/@ralphschuler.safe-array.SafeArray#array)
- [removeQueue](../wiki/@ralphschuler.safe-array.SafeArray#removequeue)

### Accessors

- [isEmpty](../wiki/@ralphschuler.safe-array.SafeArray#isempty)
- [length](../wiki/@ralphschuler.safe-array.SafeArray#length)

### Methods

- [add](../wiki/@ralphschuler.safe-array.SafeArray#add)
- [addQueued](../wiki/@ralphschuler.safe-array.SafeArray#addqueued)
- [filter](../wiki/@ralphschuler.safe-array.SafeArray#filter)
- [forEach](../wiki/@ralphschuler.safe-array.SafeArray#foreach)
- [remove](../wiki/@ralphschuler.safe-array.SafeArray#remove)
- [removeQueued](../wiki/@ralphschuler.safe-array.SafeArray#removequeued)

## Constructors

### constructor

• **new SafeArray**\<`T`\>(`items?`): [`SafeArray`](../wiki/@ralphschuler.safe-array.SafeArray)\<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `items?` | `T`[] |

#### Returns

[`SafeArray`](../wiki/@ralphschuler.safe-array.SafeArray)\<`T`\>

#### Defined in

[index.ts:6](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L6)

## Properties

### addQueue

• `Private` **addQueue**: `T`[]

#### Defined in

[index.ts:3](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L3)

___

### array

• `Private` **array**: `T`[]

#### Defined in

[index.ts:2](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L2)

___

### removeQueue

• `Private` **removeQueue**: `T`[]

#### Defined in

[index.ts:4](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L4)

## Accessors

### isEmpty

• `get` **isEmpty**(): `boolean`

#### Returns

`boolean`

#### Defined in

[index.ts:12](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L12)

___

### length

• `get` **length**(): `number`

#### Returns

`number`

#### Defined in

[index.ts:16](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L16)

## Methods

### add

▸ **add**(`item`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `item` | `T` |

#### Returns

`void`

#### Defined in

[index.ts:20](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L20)

___

### addQueued

▸ **addQueued**(): `void`

#### Returns

`void`

#### Defined in

[index.ts:49](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L49)

___

### filter

▸ **filter**(`predicate`): `T`[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `predicate` | (`item`: `T`) => `boolean` |

#### Returns

`T`[]

#### Defined in

[index.ts:28](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L28)

___

### forEach

▸ **forEach**(`callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (`item`: `T`) => `void` |

#### Returns

`void`

#### Defined in

[index.ts:38](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L38)

___

### remove

▸ **remove**(`item`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `item` | `T` |

#### Returns

`void`

#### Defined in

[index.ts:24](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L24)

___

### removeQueued

▸ **removeQueued**(): `void`

#### Returns

`void`

#### Defined in

[index.ts:53](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/safe-array/src/index.ts#L53)
