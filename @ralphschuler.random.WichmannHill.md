# Class: WichmannHill

[@ralphschuler/random](../wiki/@ralphschuler.random).WichmannHill

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator)

  ↳ **`WichmannHill`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.WichmannHill#constructor)

### Properties

- [s1](../wiki/@ralphschuler.random.WichmannHill#s1)
- [s2](../wiki/@ralphschuler.random.WichmannHill#s2)
- [s3](../wiki/@ralphschuler.random.WichmannHill#s3)
- [seed](../wiki/@ralphschuler.random.WichmannHill#seed)

### Methods

- [nextFloat](../wiki/@ralphschuler.random.WichmannHill#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.WichmannHill#nextint)
- [updateSeed](../wiki/@ralphschuler.random.WichmannHill#updateseed)

## Constructors

### constructor

• **new WichmannHill**(`seed`): [`WichmannHill`](../wiki/@ralphschuler.random.WichmannHill)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed) |

#### Returns

[`WichmannHill`](../wiki/@ralphschuler.random.WichmannHill)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#constructor)

#### Defined in

[strategies/WichmannHill.strategy.ts:10](https://github.com/ralphschuler/ts-libs/blob/78ac88b/packages/random/src/strategies/WichmannHill.strategy.ts#L10)

## Properties

### s1

• `Private` **s1**: `number`

#### Defined in

[strategies/WichmannHill.strategy.ts:6](https://github.com/ralphschuler/ts-libs/blob/78ac88b/packages/random/src/strategies/WichmannHill.strategy.ts#L6)

___

### s2

• `Private` **s2**: `number`

#### Defined in

[strategies/WichmannHill.strategy.ts:7](https://github.com/ralphschuler/ts-libs/blob/78ac88b/packages/random/src/strategies/WichmannHill.strategy.ts#L7)

___

### s3

• `Private` **s3**: `number`

#### Defined in

[strategies/WichmannHill.strategy.ts:8](https://github.com/ralphschuler/ts-libs/blob/78ac88b/packages/random/src/strategies/WichmannHill.strategy.ts#L8)

___

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#seed)

#### Defined in

[PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/78ac88b/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

## Methods

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[strategies/WichmannHill.strategy.ts:22](https://github.com/ralphschuler/ts-libs/blob/78ac88b/packages/random/src/strategies/WichmannHill.strategy.ts#L22)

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

[strategies/WichmannHill.strategy.ts:61](https://github.com/ralphschuler/ts-libs/blob/78ac88b/packages/random/src/strategies/WichmannHill.strategy.ts#L61)

___

### updateSeed

▸ **updateSeed**(): `void`

#### Returns

`void`

#### Defined in

[strategies/WichmannHill.strategy.ts:45](https://github.com/ralphschuler/ts-libs/blob/78ac88b/packages/random/src/strategies/WichmannHill.strategy.ts#L45)
