# Class: Seed

[@ralphschuler/random](../wiki/@ralphschuler.random).[Seed](../wiki/@ralphschuler.random.Seed).Seed

## Indexable

▪ [index: `number`]: `number`

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.Seed.Seed#constructor)

### Properties

- [\_buffer](../wiki/@ralphschuler.random.Seed.Seed#_buffer)

### Accessors

- [buffer](../wiki/@ralphschuler.random.Seed.Seed#buffer)
- [length](../wiki/@ralphschuler.random.Seed.Seed#length)

### Methods

- [get](../wiki/@ralphschuler.random.Seed.Seed#get)
- [set](../wiki/@ralphschuler.random.Seed.Seed#set)
- [toNumber](../wiki/@ralphschuler.random.Seed.Seed#tonumber)
- [toString](../wiki/@ralphschuler.random.Seed.Seed#tostring)

## Constructors

### constructor

• **new Seed**(`seed?`): [`Seed`](../wiki/@ralphschuler.random.Seed.Seed)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed?` | `string` \| `number` \| `Uint8Array` \| [`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer) |

#### Returns

[`Seed`](../wiki/@ralphschuler.random.Seed.Seed)

#### Defined in

[packages/random/src/Seed.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/Seed.ts#L6)

## Properties

### \_buffer

• `Private` **\_buffer**: [`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer)

#### Defined in

[packages/random/src/Seed.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/Seed.ts#L4)

## Accessors

### buffer

• `get` **buffer**(): [`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer)

#### Returns

[`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer)

#### Defined in

[packages/random/src/Seed.ts:20](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/Seed.ts#L20)

___

### length

• `get` **length**(): `number`

#### Returns

`number`

#### Defined in

[packages/random/src/Seed.ts:24](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/Seed.ts#L24)

## Methods

### get

▸ **get**(`index`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`number`

#### Defined in

[packages/random/src/Seed.ts:38](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/Seed.ts#L38)

___

### set

▸ **set**(`index`, `value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[packages/random/src/Seed.ts:42](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/Seed.ts#L42)

___

### toNumber

▸ **toNumber**(`base?`): `number`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `base` | `number` | `16` |

#### Returns

`number`

#### Defined in

[packages/random/src/Seed.ts:32](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/Seed.ts#L32)

___

### toString

▸ **toString**(`format?`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `format?` | ``"binary"`` \| ``"hex"`` |

#### Returns

`string`

#### Defined in

[packages/random/src/Seed.ts:28](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/Seed.ts#L28)
