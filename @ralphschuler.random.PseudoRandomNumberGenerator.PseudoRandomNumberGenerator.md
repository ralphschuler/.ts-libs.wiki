# Class: PseudoRandomNumberGenerator

[@ralphschuler/random](../wiki/@ralphschuler.random).[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).PseudoRandomNumberGenerator

## Hierarchy

- **`PseudoRandomNumberGenerator`**

  ↳ [`Fortuna`](../wiki/@ralphschuler.random.strategies.Fortuna.strategy.Fortuna)

  ↳ [`LaggedFibonacci`](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci)

  ↳ [`LinearCongruential`](../wiki/@ralphschuler.random.strategies.LinearCongruential.strategy.LinearCongruential)

  ↳ [`MersenneTwister`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.MersenneTwister)

  ↳ [`WichmannHill`](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill)

  ↳ [`XORShift`](../wiki/@ralphschuler.random.strategies.XORShift.strategy.XORShift)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#constructor)

### Properties

- [seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#seed)

### Methods

- [nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#nextint)

## Constructors

### constructor

• **new PseudoRandomNumberGenerator**(`seed`): [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed.Seed) |

#### Returns

[`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator)

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L6)

## Properties

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed.Seed)

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

## Methods

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L10)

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

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:24](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L24)
