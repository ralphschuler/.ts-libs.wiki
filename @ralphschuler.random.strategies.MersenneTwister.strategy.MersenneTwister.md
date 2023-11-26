# Class: MersenneTwister

[@ralphschuler/random](../wiki/@ralphschuler.random).[strategies/MersenneTwister.strategy](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy).MersenneTwister

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator)

  ↳ **`MersenneTwister`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#constructor)

### Properties

- [LOWER\_MASK](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#lower_mask)
- [M](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#m)
- [MATRIX\_A](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#matrix_a)
- [N](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#n)
- [UPPER\_MASK](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#upper_mask)
- [mt](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#mt)
- [mti](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#mti)
- [seed](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#seed)

### Methods

- [genrand\_int32](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#genrand_int32)
- [init\_genrand](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#init_genrand)
- [nextFloat](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#nextint)
- [updateSeed](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister#updateseed)

## Constructors

### constructor

• **new MersenneTwister**(`seed`): [`MersenneTwister`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed.Seed) |

#### Returns

[`MersenneTwister`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#constructor)

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:14](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L14)

## Properties

### LOWER\_MASK

• `Private` **LOWER\_MASK**: `number` = `0x7fffffff`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L10)

___

### M

• `Private` **M**: `number` = `397`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:7](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L7)

___

### MATRIX\_A

• `Private` **MATRIX\_A**: `number` = `0x9908b0df`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L8)

___

### N

• `Private` **N**: `number` = `624`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L6)

___

### UPPER\_MASK

• `Private` **UPPER\_MASK**: `number` = `0x80000000`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L9)

___

### mt

• `Private` **mt**: `Uint32Array`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:11](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L11)

___

### mti

• `Private` **mti**: `number`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:12](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L12)

___

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#seed)

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

## Methods

### genrand\_int32

▸ **genrand_int32**(): `number`

#### Returns

`number`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:66](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L66)

___

### init\_genrand

▸ **init_genrand**(`seedBuffer`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `seedBuffer` | [`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer) |

#### Returns

`void`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:24](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L24)

___

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:115](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L115)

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

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[nextInt](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#nextint)

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:24](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L24)

___

### updateSeed

▸ **updateSeed**(): `void`

#### Returns

`void`

#### Defined in

[packages/random/src/strategies/MersenneTwister.strategy.ts:48](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/MersenneTwister.strategy.ts#L48)
