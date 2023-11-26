# Class: Fortuna

[@ralphschuler/random](../wiki/@ralphschuler.random).Fortuna

## Hierarchy

- [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator)

  ↳ **`Fortuna`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.Fortuna#constructor)

### Properties

- [autoPoolIndex](../wiki/@ralphschuler.random.Fortuna#autopoolindex)
- [cipherKey](../wiki/@ralphschuler.random.Fortuna#cipherkey)
- [keySize](../wiki/@ralphschuler.random.Fortuna#keysize)
- [poolIndex](../wiki/@ralphschuler.random.Fortuna#poolindex)
- [pools](../wiki/@ralphschuler.random.Fortuna#pools)
- [reseedCounter](../wiki/@ralphschuler.random.Fortuna#reseedcounter)
- [seed](../wiki/@ralphschuler.random.Fortuna#seed)

### Methods

- [addEvent](../wiki/@ralphschuler.random.Fortuna#addevent)
- [createSeededHash](../wiki/@ralphschuler.random.Fortuna#createseededhash)
- [nextFloat](../wiki/@ralphschuler.random.Fortuna#nextfloat)
- [nextInt](../wiki/@ralphschuler.random.Fortuna#nextint)
- [reseed](../wiki/@ralphschuler.random.Fortuna#reseed)
- [updatePool](../wiki/@ralphschuler.random.Fortuna#updatepool)

## Constructors

### constructor

• **new Fortuna**(`seed`): [`Fortuna`](../wiki/@ralphschuler.random.Fortuna)

#### Parameters

| Name | Type |
| :------ | :------ |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed) |

#### Returns

[`Fortuna`](../wiki/@ralphschuler.random.Fortuna)

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[constructor](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#constructor)

#### Defined in

[strategies/Fortuna.strategy.ts:14](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L14)

## Properties

### autoPoolIndex

• `Private` **autoPoolIndex**: `number` = `0`

#### Defined in

[strategies/Fortuna.strategy.ts:12](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L12)

___

### cipherKey

• `Private` **cipherKey**: `BinaryLike`

#### Defined in

[strategies/Fortuna.strategy.ts:11](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L11)

___

### keySize

• `Private` `Readonly` **keySize**: `number` = `32`

#### Defined in

[strategies/Fortuna.strategy.ts:10](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L10)

___

### poolIndex

• `Private` **poolIndex**: `number` = `0`

#### Defined in

[strategies/Fortuna.strategy.ts:8](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L8)

___

### pools

• `Private` **pools**: `Buffer`[]

#### Defined in

[strategies/Fortuna.strategy.ts:7](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L7)

___

### reseedCounter

• `Private` **reseedCounter**: `number` = `0`

#### Defined in

[strategies/Fortuna.strategy.ts:9](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L9)

___

### seed

• `Protected` **seed**: [`Seed`](../wiki/@ralphschuler.random.Seed)

#### Inherited from

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[seed](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#seed)

#### Defined in

[PseudoRandomNumberGenerator.ts:4](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/PseudoRandomNumberGenerator.ts#L4)

## Methods

### addEvent

▸ **addEvent**(`event`, `poolIndex?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Buffer` |
| `poolIndex` | `number` |

#### Returns

`void`

#### Defined in

[strategies/Fortuna.strategy.ts:23](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L23)

___

### createSeededHash

▸ **createSeededHash**(`data`): `Buffer`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Buffer` |

#### Returns

`Buffer`

#### Defined in

[strategies/Fortuna.strategy.ts:42](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L42)

___

### nextFloat

▸ **nextFloat**(): `number`

#### Returns

`number`

#### Overrides

[PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator).[nextFloat](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator#nextfloat)

#### Defined in

[strategies/Fortuna.strategy.ts:97](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L97)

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

[strategies/Fortuna.strategy.ts:115](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L115)

___

### reseed

▸ **reseed**(): `void`

#### Returns

`void`

#### Defined in

[strategies/Fortuna.strategy.ts:76](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L76)

___

### updatePool

▸ **updatePool**(): `void`

#### Returns

`void`

#### Defined in

[strategies/Fortuna.strategy.ts:59](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/random/src/strategies/Fortuna.strategy.ts#L59)
