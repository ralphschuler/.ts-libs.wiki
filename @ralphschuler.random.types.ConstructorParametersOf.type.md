# Module: types/ConstructorParametersOf.type

## Table of contents

### Type Aliases

- [ConstructorParametersOf](../wiki/@ralphschuler.random.types.ConstructorParametersOf.type#constructorparametersof)

## Type Aliases

### ConstructorParametersOf

Ƭ **ConstructorParametersOf**\<`T`\>: `T` extends [`ConstructorFunction`](../wiki/@ralphschuler.random.types.ConstructorFunction.type#constructorfunction)\<`unknown`, infer Args\> ? `Args` : `never`

Extracts the constructor parameter types of a constructor function.
Utilizes conditional types to ensure T is a constructor.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[packages/random/src/types/ConstructorParametersOf.type.ts:7](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/types/ConstructorParametersOf.type.ts#L7)
