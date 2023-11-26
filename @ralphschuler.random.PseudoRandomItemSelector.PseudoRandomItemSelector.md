# Class: PseudoRandomItemSelector\<T\>

[@ralphschuler/random](../wiki/@ralphschuler.random).[PseudoRandomItemSelector](../wiki/@ralphschuler.random.PseudoRandomItemSelector).PseudoRandomItemSelector

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#itemsymbol) |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector#constructor)

### Properties

- [items](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector#items)
- [mostLikelyItem](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector#mostlikelyitem)
- [rng](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector#rng)

### Methods

- [select](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector#select)

## Constructors

### constructor

• **new PseudoRandomItemSelector**\<`T`\>(`items`): [`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#itemsymbol) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `items` | [`Item`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#item)\<`T`\>[] |

#### Returns

[`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector)\<`T`\>

#### Defined in

[packages/random/src/PseudoRandomItemSelector.ts:18](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomItemSelector.ts#L18)

• **new PseudoRandomItemSelector**\<`T`\>(`items`, `seed`): [`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#itemsymbol) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `items` | [`Item`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#item)\<`T`\>[] |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed.Seed) |

#### Returns

[`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector)\<`T`\>

#### Defined in

[packages/random/src/PseudoRandomItemSelector.ts:19](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomItemSelector.ts#L19)

• **new PseudoRandomItemSelector**\<`T`\>(`items`, `rng`): [`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#itemsymbol) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `items` | [`Item`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#item)\<`T`\>[] |
| `rng` | [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator) \| [`ConstructorFunction`](../wiki/@ralphschuler.random.types.ConstructorFunction.type#constructorfunction)\<[`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator), `unknown`[]\> |

#### Returns

[`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector)\<`T`\>

#### Defined in

[packages/random/src/PseudoRandomItemSelector.ts:20](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomItemSelector.ts#L20)

• **new PseudoRandomItemSelector**\<`T`\>(`items`, `rng?`, `seed?`): [`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#itemsymbol) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `items` | [`Item`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#item)\<`T`\>[] |
| `rng?` | [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator) \| [`ConstructorFunction`](../wiki/@ralphschuler.random.types.ConstructorFunction.type#constructorfunction)\<[`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator), `unknown`[]\> |
| `seed?` | [`Seed`](../wiki/@ralphschuler.random.Seed.Seed) |

#### Returns

[`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector.PseudoRandomItemSelector)\<`T`\>

#### Defined in

[packages/random/src/PseudoRandomItemSelector.ts:24](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomItemSelector.ts#L24)

## Properties

### items

• `Private` **items**: [`Item`](../wiki/@ralphschuler.random.PseudoRandomItemSelector#item)\<`T`\>[] = `[]`

#### Defined in

[packages/random/src/PseudoRandomItemSelector.ts:14](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomItemSelector.ts#L14)

___

### mostLikelyItem

• `Private` **mostLikelyItem**: `T`

#### Defined in

[packages/random/src/PseudoRandomItemSelector.ts:16](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomItemSelector.ts#L16)

___

### rng

• `Private` **rng**: [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator.PseudoRandomNumberGenerator)

#### Defined in

[packages/random/src/PseudoRandomItemSelector.ts:15](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomItemSelector.ts#L15)

## Methods

### select

▸ **select**(): `T`

#### Returns

`T`

#### Defined in

[packages/random/src/PseudoRandomItemSelector.ts:66](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/PseudoRandomItemSelector.ts#L66)
