# Class: WichmannHill

[@ralphschuler/random](../wiki/@ralphschuler.random).[strategies/WichmannHill.strategy](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy).WichmannHill

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator)

  ↳ **`WichmannHill`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill#constructor)

### Properties

- [s1](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill#s1)
- [s2](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill#s2)
- [s3](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill#s3)
- [seed](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill#seed)

### Methods

- [nextFloat](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill#nextint)
- [updateSeed](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill#updateseed)

## Constructors

### constructor

• **new WichmannHill**(`seed`): [`WichmannHill`](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed.Seed) |

#### Returns

[`WichmannHill`](../wiki/@ralphschuler.random.strategies.WichmannHill.strategy.WichmannHill)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#constructor)

#### Defined in

[packages/random/src/strategies/WichmannHill.strategy.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/WichmannHill.strategy.ts#L10)

## Properties

### s1

• `Private` **s1**: `number`

#### Defined in

[packages/random/src/strategies/WichmannHill.strategy.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/WichmannHill.strategy.ts#L6)

___

### s2

• `Private` **s2**: `number`

#### Defined in

[packages/random/src/strategies/WichmannHill.strategy.ts:7](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/WichmannHill.strategy.ts#L7)

___

### s3

• `Private` **s3**: `number`

#### Defined in

[packages/random/src/strategies/WichmannHill.strategy.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/WichmannHill.strategy.ts#L8)

___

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

[packages/random/src/strategies/WichmannHill.strategy.ts:22](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/WichmannHill.strategy.ts#L22)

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

[packages/random/src/strategies/WichmannHill.strategy.ts:61](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/WichmannHill.strategy.ts#L61)

___

### updateSeed

▸ **updateSeed**(): `void`

#### Returns

`void`

#### Defined in

[packages/random/src/strategies/WichmannHill.strategy.ts:45](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/WichmannHill.strategy.ts#L45)
