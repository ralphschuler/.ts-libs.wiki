# Class: BetterSet\<v\>

[@ralphschuler/better-set](../wiki/@ralphschuler.better-set).BetterSet

## Type parameters

| Name |
| :------ |
| `v` |

## Hierarchy

- `Set`\<`v`\>

  ↳ **`BetterSet`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.better-set.BetterSet#constructor)

### Properties

- [[toStringTag]](../wiki/@ralphschuler.better-set.BetterSet#%5Btostringtag%5D)
- [size](../wiki/@ralphschuler.better-set.BetterSet#size)
- [[species]](../wiki/@ralphschuler.better-set.BetterSet#%5Bspecies%5D)

### Methods

- [[iterator]](../wiki/@ralphschuler.better-set.BetterSet#%5Biterator%5D)
- [add](../wiki/@ralphschuler.better-set.BetterSet#add)
- [both](../wiki/@ralphschuler.better-set.BetterSet#both)
- [clear](../wiki/@ralphschuler.better-set.BetterSet#clear)
- [delete](../wiki/@ralphschuler.better-set.BetterSet#delete)
- [entries](../wiki/@ralphschuler.better-set.BetterSet#entries)
- [except](../wiki/@ralphschuler.better-set.BetterSet#except)
- [filter](../wiki/@ralphschuler.better-set.BetterSet#filter)
- [forEach](../wiki/@ralphschuler.better-set.BetterSet#foreach)
- [has](../wiki/@ralphschuler.better-set.BetterSet#has)
- [keys](../wiki/@ralphschuler.better-set.BetterSet#keys)
- [merge](../wiki/@ralphschuler.better-set.BetterSet#merge)
- [values](../wiki/@ralphschuler.better-set.BetterSet#values)

## Constructors

### constructor

• **new BetterSet**\<`v`\>(`values?`): [`BetterSet`](../wiki/@ralphschuler.better-set.BetterSet)\<`v`\>

#### Type parameters

| Name |
| :------ |
| `v` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `values?` | ``null`` \| readonly `v`[] |

#### Returns

[`BetterSet`](../wiki/@ralphschuler.better-set.BetterSet)\<`v`\>

#### Inherited from

Set\<v\>.constructor

#### Defined in

node_modules/typescript/lib/lib.es2015.collection.d.ts:116

• **new BetterSet**\<`v`\>(`iterable?`): [`BetterSet`](../wiki/@ralphschuler.better-set.BetterSet)\<`v`\>

#### Type parameters

| Name |
| :------ |
| `v` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `iterable?` | ``null`` \| `Iterable`\<`v`\> |

#### Returns

[`BetterSet`](../wiki/@ralphschuler.better-set.BetterSet)\<`v`\>

#### Inherited from

Set\<v\>.constructor

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:207

## Properties

### [toStringTag]

• `Readonly` **[toStringTag]**: `string`

#### Inherited from

Set.[toStringTag]

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:145

___

### size

• `Readonly` **size**: `number`

#### Inherited from

Set.size

#### Defined in

node_modules/typescript/lib/lib.es2015.collection.d.ts:112

___

### [species]

▪ `Static` `Readonly` **[species]**: `SetConstructor`

#### Inherited from

Set.[species]

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:322

## Methods

### [iterator]

▸ **[iterator]**(): `IterableIterator`\<`v`\>

Iterates over values in the set.

#### Returns

`IterableIterator`\<`v`\>

#### Inherited from

Set.[iterator]

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:170

___

### add

▸ **add**(`value`): [`BetterSet`](../wiki/@ralphschuler.better-set.BetterSet)\<`v`\>

Appends a new element with a specified value to the end of the Set.

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `v` |

#### Returns

[`BetterSet`](../wiki/@ralphschuler.better-set.BetterSet)\<`v`\>

#### Inherited from

Set.add

#### Defined in

node_modules/typescript/lib/lib.es2015.collection.d.ts:93

___

### both

▸ **both**(`set`): `Set`\<`v`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `set` | `Set`\<`v`\> |

#### Returns

`Set`\<`v`\>

#### Defined in

[packages/better-set/src/index.ts:27](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/better-set/src/index.ts#L27)

___

### clear

▸ **clear**(): `void`

#### Returns

`void`

#### Inherited from

Set.clear

#### Defined in

node_modules/typescript/lib/lib.es2015.collection.d.ts:95

___

### delete

▸ **delete**(`value`): `boolean`

Removes a specified value from the Set.

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `v` |

#### Returns

`boolean`

Returns true if an element in the Set existed and has been removed, or false if the element does not exist.

#### Inherited from

Set.delete

#### Defined in

node_modules/typescript/lib/lib.es2015.collection.d.ts:100

___

### entries

▸ **entries**(): `IterableIterator`\<[`v`, `v`]\>

Returns an iterable of [v,v] pairs for every value `v` in the set.

#### Returns

`IterableIterator`\<[`v`, `v`]\>

#### Inherited from

Set.entries

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:174

___

### except

▸ **except**(`set`): `Set`\<`v`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `set` | `Set`\<`v`\> |

#### Returns

`Set`\<`v`\>

#### Defined in

[packages/better-set/src/index.ts:18](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/better-set/src/index.ts#L18)

___

### filter

▸ **filter**(`predicate`): [`BetterSet`](../wiki/@ralphschuler.better-set.BetterSet)\<`v`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `predicate` | (`v`: `v`) => `boolean` |

#### Returns

[`BetterSet`](../wiki/@ralphschuler.better-set.BetterSet)\<`v`\>

#### Defined in

[packages/better-set/src/index.ts:2](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/better-set/src/index.ts#L2)

___

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

Executes a provided function once per each value in the Set object, in insertion order.

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`value`: `v`, `value2`: `v`, `set`: `Set`\<`v`\>) => `void` |
| `thisArg?` | `any` |

#### Returns

`void`

#### Inherited from

Set.forEach

#### Defined in

node_modules/typescript/lib/lib.es2015.collection.d.ts:104

___

### has

▸ **has**(`value`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `v` |

#### Returns

`boolean`

a boolean indicating whether an element with the specified value exists in the Set or not.

#### Inherited from

Set.has

#### Defined in

node_modules/typescript/lib/lib.es2015.collection.d.ts:108

___

### keys

▸ **keys**(): `IterableIterator`\<`v`\>

Despite its name, returns an iterable of the values in the set.

#### Returns

`IterableIterator`\<`v`\>

#### Inherited from

Set.keys

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:178

___

### merge

▸ **merge**(`set`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `set` | `Set`\<`v`\> |

#### Returns

`void`

#### Defined in

[packages/better-set/src/index.ts:11](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/better-set/src/index.ts#L11)

___

### values

▸ **values**(): `IterableIterator`\<`v`\>

Returns an iterable of values in the set.

#### Returns

`IterableIterator`\<`v`\>

#### Inherited from

Set.values

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:183
