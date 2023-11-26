# Class: Fortuna

[@ralphschuler/random](../wiki/@ralphschuler.random).[strategies/Fortuna.strategy](../wiki/@ralphschuler.random.strategies.Fortuna.strategy).Fortuna

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator)

  ↳ **`Fortuna`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#constructor)

### Properties

- [autoPoolIndex](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#autopoolindex)
- [cipherKey](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#cipherkey)
- [keySize](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#keysize)
- [poolIndex](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#poolindex)
- [pools](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#pools)
- [reseedCounter](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#reseedcounter)
- [seed](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#seed)

### Methods

- [addEvent](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#addevent)
- [createSeededHash](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#createseededhash)
- [nextFloat](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#nextint)
- [reseed](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#reseed)
- [updatePool](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna#updatepool)

## Constructors

### constructor

• **new Fortuna**(`seed`): [`Fortuna`](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed.Seed) |

#### Returns

[`Fortuna`](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#constructor)

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:14](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L14)

## Properties

### autoPoolIndex

• `Private` **autoPoolIndex**: `number` = `0`

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:12](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L12)

___

### cipherKey

• `Private` **cipherKey**: [`BinaryLike`](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.%3Cinternal%3E#binarylike)

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:11](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L11)

___

### keySize

• `Private` `Readonly` **keySize**: `number` = `32`

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L10)

___

### poolIndex

• `Private` **poolIndex**: `number` = `0`

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L8)

___

### pools

• `Private` **pools**: [`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer)[]

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:7](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L7)

___

### reseedCounter

• `Private` **reseedCounter**: `number` = `0`

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L9)

___

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#seed)

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

## Methods

### addEvent

▸ **addEvent**(`event`, `poolIndex?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer) |
| `poolIndex` | `number` |

#### Returns

`void`

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:23](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L23)

___

### createSeededHash

▸ **createSeededHash**(`data`): [`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer) |

#### Returns

[`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer)

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:42](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L42)

___

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:97](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L97)

___

### nextInt

▸ **nextInt**(`min`, `max`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `number` |
| `max` | `number` |

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[nextInt](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#nextint)

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:115](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L115)

___

### reseed

▸ **reseed**(): `void`

#### Returns

`void`

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:76](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L76)

___

### updatePool

▸ **updatePool**(): `void`

#### Returns

`void`

#### Defined in

[packages/random/src/strategies/Fortuna.strategy.ts:59](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/Fortuna.strategy.ts#L59)
