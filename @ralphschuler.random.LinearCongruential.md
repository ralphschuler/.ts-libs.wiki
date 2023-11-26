# Class: LinearCongruential

[@ralphschuler/random](../wiki/@ralphschuler.random).LinearCongruential

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator)

  ↳ **`LinearCongruential`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.LinearCongruential#constructor)

### Properties

- [seed](../wiki/@ralphschuler.random.LinearCongruential#seed)

### Methods

- [nextFloat](../wiki/@ralphschuler.random.LinearCongruential#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.LinearCongruential#nextint)

## Constructors

### constructor

• **new LinearCongruential**(`seed`): [`LinearCongruential`](../wiki/@ralphschuler.random.LinearCongruential)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed) |

#### Returns

[`LinearCongruential`](../wiki/@ralphschuler.random.LinearCongruential)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#constructor)

#### Defined in

[strategies/LinearCongruential.strategy.ts:6](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/random/src/strategies/LinearCongruential.strategy.ts#L6)

## Properties

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#seed)

#### Defined in

[PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

## Methods

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[strategies/LinearCongruential.strategy.ts:10](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/random/src/strategies/LinearCongruential.strategy.ts#L10)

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

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[nextInt](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#nextint)

#### Defined in

[strategies/LinearCongruential.strategy.ts:36](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/random/src/strategies/LinearCongruential.strategy.ts#L36)
