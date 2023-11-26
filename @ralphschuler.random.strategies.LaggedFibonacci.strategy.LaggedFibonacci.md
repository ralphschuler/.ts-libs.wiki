# Class: LaggedFibonacci

[@ralphschuler/random](../wiki/@ralphschuler.random).[strategies/LaggedFibonacci.strategy](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy).LaggedFibonacci

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator)

  ↳ **`LaggedFibonacci`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#constructor)

### Properties

- [index](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#index)
- [j](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#j)
- [k](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#k)
- [s](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#s)
- [seed](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#seed)
- [size](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#size)

### Methods

- [initializeSeedArray](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#initializeseedarray)
- [nextFloat](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci#nextint)

## Constructors

### constructor

• **new LaggedFibonacci**(`seed`, `size?`, `j?`, `k?`): [`LaggedFibonacci`](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed.Seed) | `undefined` |
| `size` | `number` | `100` |
| `j` | `number` | `24` |
| `k` | `number` | `55` |

#### Returns

[`LaggedFibonacci`](../wiki/@ralphschuler.random.strategies.LaggedFibonacci.strategy.LaggedFibonacci)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#constructor)

#### Defined in

[packages/random/src/strategies/LaggedFibonacci.strategy.ts:12](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L12)

## Properties

### index

• `Private` **index**: `number`

#### Defined in

[packages/random/src/strategies/LaggedFibonacci.strategy.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L10)

___

### j

• `Private` **j**: `number`

#### Defined in

[packages/random/src/strategies/LaggedFibonacci.strategy.ts:7](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L7)

___

### k

• `Private` **k**: `number`

#### Defined in

[packages/random/src/strategies/LaggedFibonacci.strategy.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L8)

___

### s

• `Private` **s**: [`Buffer`](../wiki/@ralphschuler.random.strategies.MersenneTwister.strategy.%3Cinternal%3E#buffer)[]

#### Defined in

[packages/random/src/strategies/LaggedFibonacci.strategy.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L9)

___

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#seed)

#### Defined in

[packages/random/src/PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

___

### size

• `Private` **size**: `number`

#### Defined in

[packages/random/src/strategies/LaggedFibonacci.strategy.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L6)

## Methods

### initializeSeedArray

▸ **initializeSeedArray**(): `void`

#### Returns

`void`

#### Defined in

[packages/random/src/strategies/LaggedFibonacci.strategy.ts:26](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L26)

___

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[packages/random/src/strategies/LaggedFibonacci.strategy.ts:45](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L45)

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
