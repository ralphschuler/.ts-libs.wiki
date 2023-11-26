# Module: @ralphschuler/random

## Table of contents

### Classes

- [Fortuna](../wiki/@ralphschuler.random.Fortuna)
- [LaggedFibonacci](../wiki/@ralphschuler.random.LaggedFibonacci)
- [LinearCongruential](../wiki/@ralphschuler.random.LinearCongruential)
- [MersenneTwister](../wiki/@ralphschuler.random.MersenneTwister)
- [PseudoRandomItemSelector](../wiki/@ralphschuler.random.PseudoRandomItemSelector)
- [PseudoRandomNumberGenerator](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator)
- [Seed](../wiki/@ralphschuler.random.Seed)
- [WichmannHill](../wiki/@ralphschuler.random.WichmannHill)
- [XORShift](../wiki/@ralphschuler.random.XORShift)

### Type Aliases

- [Item](../wiki/@ralphschuler.random#item)
- [ItemSymbol](../wiki/@ralphschuler.random#itemsymbol)

## Type Aliases

### Item

Ƭ **Item**\<`T`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random#itemsymbol) |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `value` | `T` |
| `weightPercentage` | `number` |

#### Defined in

[PseudoRandomItemSelector.ts:8](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/random/src/PseudoRandomItemSelector.ts#L8)

___

### ItemSymbol

Ƭ **ItemSymbol**: `symbol` \| `string` \| `number`

#### Defined in

[PseudoRandomItemSelector.ts:6](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/random/src/PseudoRandomItemSelector.ts#L6)
