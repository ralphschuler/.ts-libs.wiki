# Class: LinearCongruential

[@ralphschuler/random](../wiki/@ralphschuler.random).[strategies/LinearCongruential.strategy](../wiki/@ralphschuler.random.strategies.LinearCongruential.strategy).LinearCongruential

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator)

  ↳ **`LinearCongruential`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.strategies.LinearCongruential.strategy.LinearCongruential#constructor)

### Properties

- [seed](../wiki/@ralphschuler.random.strategies.LinearCongruential.strategy.LinearCongruential#seed)

### Methods

- [nextFloat](../wiki/@ralphschuler.random.strategies.LinearCongruential.strategy.LinearCongruential#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.strategies.LinearCongruential.strategy.LinearCongruential#nextint)

## Constructors

### constructor

• **new LinearCongruential**(`seed`): [`LinearCongruential`](../wiki/@ralphschuler.random.strategies.LinearCongruential.strategy.LinearCongruential)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed.Seed) |

#### Returns

[`LinearCongruential`](../wiki/@ralphschuler.random.strategies.LinearCongruential.strategy.LinearCongruential)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#constructor)

#### Defined in

[packages/random/src/strategies/LinearCongruential.strategy.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LinearCongruential.strategy.ts#L6)

## Properties

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#seed)

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

## Methods

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[packages/random/src/strategies/LinearCongruential.strategy.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LinearCongruential.strategy.ts#L10)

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

[packages/random/src/strategies/LinearCongruential.strategy.ts:36](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LinearCongruential.strategy.ts#L36)
