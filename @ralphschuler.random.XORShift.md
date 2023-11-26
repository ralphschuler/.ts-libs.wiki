# Class: XORShift

[@ralphschuler/random](../wiki/@ralphschuler.random).XORShift

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator)

  ↳ **`XORShift`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.XORShift#constructor)

### Properties

- [seed](../wiki/@ralphschuler.random.XORShift#seed)
- [state](../wiki/@ralphschuler.random.XORShift#state)

### Methods

- [nextFloat](../wiki/@ralphschuler.random.XORShift#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.XORShift#nextint)

## Constructors

### constructor

• **new XORShift**(`seed`): [`XORShift`](../wiki/@ralphschuler.random.XORShift)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed) |

#### Returns

[`XORShift`](../wiki/@ralphschuler.random.XORShift)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#constructor)

#### Defined in

[strategies/XORShift.strategy.ts:8](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/random/src/strategies/XORShift.strategy.ts#L8)

## Properties

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#seed)

#### Defined in

[PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

___

### state

• `Private` **state**: `number`

#### Defined in

[strategies/XORShift.strategy.ts:6](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/random/src/strategies/XORShift.strategy.ts#L6)

## Methods

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[strategies/XORShift.strategy.ts:23](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/random/src/strategies/XORShift.strategy.ts#L23)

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

[strategies/XORShift.strategy.ts:47](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/random/src/strategies/XORShift.strategy.ts#L47)
