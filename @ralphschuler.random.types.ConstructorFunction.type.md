# Module: types/ConstructorFunction.type

## Table of contents

### Type Aliases

- [ConstructorFunction](../wiki/@ralphschuler.random.types.ConstructorFunction.type#constructorfunction)

## Type Aliases

### ConstructorFunction

Ƭ **ConstructorFunction**\<`T`, `Args`\>: (...`args`: `Args`) => `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `Args` | extends `unknown`[] = `unknown`[] |

#### Type declaration

• (`...args`): `T`

Constructor function type that takes any number of arguments and returns an instance of T.
Args is an array of unknown types for better type safety.

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `Args` |

##### Returns

`T`

#### Defined in

[packages/random/src/types/ConstructorFunction.type.ts:5](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/types/ConstructorFunction.type.ts#L5)
