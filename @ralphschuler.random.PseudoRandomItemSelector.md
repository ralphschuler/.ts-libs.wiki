# Class: PseudoRandomItemSelector\<T\>

[@ralphschuler/random](../wiki/@ralphschuler.random).PseudoRandomItemSelector

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random#itemsymbol) |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.random.PseudoRandomItemSelector#constructor)

### Properties

- [items](../wiki/@ralphschuler.random.PseudoRandomItemSelector#items)
- [mostLikelyItem](../wiki/@ralphschuler.random.PseudoRandomItemSelector#mostlikelyitem)
- [rng](../wiki/@ralphschuler.random.PseudoRandomItemSelector#rng)

### Methods

- [select](../wiki/@ralphschuler.random.PseudoRandomItemSelector#select)

## Constructors

### constructor

• **new PseudoRandomItemSelector**\<`T`\>(`items`): [`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random#itemsymbol) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `items` | [`Item`](../wiki/@ralphschuler.random#item)\<`T`\>[] |

#### Returns

[`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector)\<`T`\>

#### Defined in

[PseudoRandomItemSelector.ts:18](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/random/src/PseudoRandomItemSelector.ts#L18)

• **new PseudoRandomItemSelector**\<`T`\>(`items`, `seed`): [`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random#itemsymbol) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `items` | [`Item`](../wiki/@ralphschuler.random#item)\<`T`\>[] |
| `seed` | [`Seed`](../wiki/@ralphschuler.random.Seed) |

#### Returns

[`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector)\<`T`\>

#### Defined in

[PseudoRandomItemSelector.ts:19](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/random/src/PseudoRandomItemSelector.ts#L19)

• **new PseudoRandomItemSelector**\<`T`\>(`items`, `rng`): [`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random#itemsymbol) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `items` | [`Item`](../wiki/@ralphschuler.random#item)\<`T`\>[] |
| `rng` | [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator) \| `ConstructorFunction`\<[`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator), `unknown`[]\> |

#### Returns

[`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector)\<`T`\>

#### Defined in

[PseudoRandomItemSelector.ts:20](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/random/src/PseudoRandomItemSelector.ts#L20)

• **new PseudoRandomItemSelector**\<`T`\>(`items`, `rng?`, `seed?`): [`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector)\<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ItemSymbol`](../wiki/@ralphschuler.random#itemsymbol) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `items` | [`Item`](../wiki/@ralphschuler.random#item)\<`T`\>[] |
| `rng?` | [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator) \| `ConstructorFunction`\<[`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator), `unknown`[]\> |
| `seed?` | [`Seed`](../wiki/@ralphschuler.random.Seed) |

#### Returns

[`PseudoRandomItemSelector`](../wiki/@ralphschuler.random.PseudoRandomItemSelector)\<`T`\>

#### Defined in

[PseudoRandomItemSelector.ts:24](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/random/src/PseudoRandomItemSelector.ts#L24)

## Properties

### items

• `Private` **items**: [`Item`](../wiki/@ralphschuler.random#item)\<`T`\>[] = `[]`

#### Defined in

[PseudoRandomItemSelector.ts:14](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/random/src/PseudoRandomItemSelector.ts#L14)

___

### mostLikelyItem

• `Private` **mostLikelyItem**: `T`

#### Defined in

[PseudoRandomItemSelector.ts:16](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/random/src/PseudoRandomItemSelector.ts#L16)

___

### rng

• `Private` **rng**: [`PseudoRandomNumberGenerator`](../wiki/@ralphschuler.random.PseudoRandomNumberGenerator)

#### Defined in

[PseudoRandomItemSelector.ts:15](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/random/src/PseudoRandomItemSelector.ts#L15)

## Methods

### select

▸ **select**(): `T`

#### Returns

`T`

#### Defined in

[PseudoRandomItemSelector.ts:66](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/random/src/PseudoRandomItemSelector.ts#L66)
