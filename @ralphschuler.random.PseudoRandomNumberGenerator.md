# Class: PseudoRandomNumberGenerator

[@ralphschuler/random](../wiki/@ralphschuler.random).PseudoRandomNumberGenerator

## Hierarchy

- **`PseudoRandomNumberGenerator`**

  ↳ [`Fortuna`](../wiki/@ralphschuler.random.Fortuna)

  ↳ [`LaggedFibonacci`](../wiki/@ralphschuler.random.LaggedFibonacci)

  ↳ [`LinearCongruential`](../wiki/@ralphschuler.random.LinearCongruential)

  ↳ [`MersenneTwister`](../wiki/@ralphschuler.random.MersenneTwister)

  ↳ [`WichmannHill`](../wiki/@ralphschuler.random.WichmannHill)

  ↳ [`XORShift`](../wiki/@ralphschuler.random.XORShift)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#constructor)

### Properties

- [seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#seed)

### Methods

- [nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#nextint)

## Constructors

### constructor

• **new PseudoRandomNumberGenerator**(`seed`): [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed) |

#### Returns

[`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator)

#### Defined in

[PseudoRandomNumberGenerator.ts:6](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/PseudoRandomNumberGenerator.ts#L6)

## Properties

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed)

#### Defined in

[PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

## Methods

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Defined in

[PseudoRandomNumberGenerator.ts:10](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/PseudoRandomNumberGenerator.ts#L10)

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

[PseudoRandomNumberGenerator.ts:24](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/PseudoRandomNumberGenerator.ts#L24)
