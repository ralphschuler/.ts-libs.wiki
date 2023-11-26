# Class: XORShift

[@ralphschuler/random](../wiki/@ralphschuler.random).[strategies/XORShift.strategy](../wiki/@ralphschuler.random.strategies.XORShift.strategy).XORShift

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator)

  ↳ **`XORShift`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.strategies.XORShift.strategy.XORShift#constructor)

### Properties

- [seed](../wiki/@ralphschuler.random.strategies.XORShift.strategy.XORShift#seed)
- [state](../wiki/@ralphschuler.random.strategies.XORShift.strategy.XORShift#state)

### Methods

- [nextFloat](../wiki/@ralphschuler.random.strategies.XORShift.strategy.XORShift#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.strategies.XORShift.strategy.XORShift#nextint)

## Constructors

### constructor

• **new XORShift**(`seed`): [`XORShift`](../wiki/@ralphschuler.random.strategies.XORShift.strategy.XORShift)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed.Seed) |

#### Returns

[`XORShift`](../wiki/@ralphschuler.random.strategies.XORShift.strategy.XORShift)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#constructor)

#### Defined in

[packages/random/src/strategies/XORShift.strategy.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/XORShift.strategy.ts#L8)

## Properties

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#seed)

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

___

### state

• `Private` **state**: `number`

#### Defined in

[packages/random/src/strategies/XORShift.strategy.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/XORShift.strategy.ts#L6)

## Methods

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[packages/random/src/strategies/XORShift.strategy.ts:23](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/XORShift.strategy.ts#L23)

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

[packages/random/src/strategies/XORShift.strategy.ts:47](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/XORShift.strategy.ts#L47)
