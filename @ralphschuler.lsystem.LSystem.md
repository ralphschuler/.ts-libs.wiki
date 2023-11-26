# Class: LSystem

[@ralphschuler/lsystem](../wiki/@ralphschuler.lsystem).LSystem

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.lsystem.LSystem#constructor)

### Properties

- [axiom](../wiki/@ralphschuler.lsystem.LSystem#axiom)
- [rules](../wiki/@ralphschuler.lsystem.LSystem#rules)

### Methods

- [applyRules](../wiki/@ralphschuler.lsystem.LSystem#applyrules)
- [generate](../wiki/@ralphschuler.lsystem.LSystem#generate)
- [getRandomRule](../wiki/@ralphschuler.lsystem.LSystem#getrandomrule)

## Constructors

### constructor

• **new LSystem**(`axiom`, `rules`): [`LSystem`](../wiki/@ralphschuler.lsystem.LSystem)

#### Parameters

| Name | Type |
| :------ | :------ |
| `axiom` | `string` |
| `rules` | [`Rule`](../wiki/@ralphschuler.lsystem#rule)[] |

#### Returns

[`LSystem`](../wiki/@ralphschuler.lsystem.LSystem)

#### Defined in

[index.ts:21](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/lsystem/src/index.ts#L21)

## Properties

### axiom

• `Private` **axiom**: `string`

#### Defined in

[index.ts:18](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/lsystem/src/index.ts#L18)

___

### rules

• `Private` **rules**: [`Rule`](../wiki/@ralphschuler.lsystem#rule)[]

#### Defined in

[index.ts:19](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/lsystem/src/index.ts#L19)

## Methods

### applyRules

▸ **applyRules**(`str`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

#### Defined in

[index.ts:34](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/lsystem/src/index.ts#L34)

___

### generate

▸ **generate**(`iterations`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `iterations` | `number` |

#### Returns

`string`

#### Defined in

[index.ts:26](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/lsystem/src/index.ts#L26)

___

### getRandomRule

▸ **getRandomRule**(`rules`): [`Rule`](../wiki/@ralphschuler.lsystem#rule)

#### Parameters

| Name | Type |
| :------ | :------ |
| `rules` | [`Rule`](../wiki/@ralphschuler.lsystem#rule)[] |

#### Returns

[`Rule`](../wiki/@ralphschuler.lsystem#rule)

#### Defined in

[index.ts:48](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/lsystem/src/index.ts#L48)
