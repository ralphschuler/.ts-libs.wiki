# Class: LaggedFibonacci

[@ralphschuler/random](../wiki/@ralphschuler.random).LaggedFibonacci

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator)

  ↳ **`LaggedFibonacci`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.LaggedFibonacci#constructor)

### Properties

- [index](../wiki/@ralphschuler.random.LaggedFibonacci#index)
- [j](../wiki/@ralphschuler.random.LaggedFibonacci#j)
- [k](../wiki/@ralphschuler.random.LaggedFibonacci#k)
- [s](../wiki/@ralphschuler.random.LaggedFibonacci#s)
- [seed](../wiki/@ralphschuler.random.LaggedFibonacci#seed)
- [size](../wiki/@ralphschuler.random.LaggedFibonacci#size)

### Methods

- [initializeSeedArray](../wiki/@ralphschuler.random.LaggedFibonacci#initializeseedarray)
- [nextFloat](../wiki/@ralphschuler.random.LaggedFibonacci#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.LaggedFibonacci#nextint)

## Constructors

### constructor

• **new LaggedFibonacci**(`seed`, `size?`, `j?`, `k?`): [`LaggedFibonacci`](../wiki/@ralphschuler.random.LaggedFibonacci)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed) | `undefined` |
| `size` | `number` | `100` |
| `j` | `number` | `24` |
| `k` | `number` | `55` |

#### Returns

[`LaggedFibonacci`](../wiki/@ralphschuler.random.LaggedFibonacci)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#constructor)

#### Defined in

[strategies/LaggedFibonacci.strategy.ts:12](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L12)

## Properties

### index

• `Private` **index**: `number`

#### Defined in

[strategies/LaggedFibonacci.strategy.ts:10](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L10)

___

### j

• `Private` **j**: `number`

#### Defined in

[strategies/LaggedFibonacci.strategy.ts:7](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L7)

___

### k

• `Private` **k**: `number`

#### Defined in

[strategies/LaggedFibonacci.strategy.ts:8](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L8)

___

### s

• `Private` **s**: `Buffer`[]

#### Defined in

[strategies/LaggedFibonacci.strategy.ts:9](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L9)

___

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#seed)

#### Defined in

[PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

___

### size

• `Private` **size**: `number`

#### Defined in

[strategies/LaggedFibonacci.strategy.ts:6](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L6)

## Methods

### initializeSeedArray

▸ **initializeSeedArray**(): `void`

#### Returns

`void`

#### Defined in

[strategies/LaggedFibonacci.strategy.ts:26](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L26)

___

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[strategies/LaggedFibonacci.strategy.ts:45](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/strategies/LaggedFibonacci.strategy.ts#L45)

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

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[nextInt](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#nextint)

#### Defined in

[PseudoRandomNumberGenerator.ts:24](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/random/src/PseudoRandomNumberGenerator.ts#L24)
