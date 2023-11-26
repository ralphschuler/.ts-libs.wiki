# Module: types/ClassOrInstance.type

## Table of contents

### Type Aliases

- [ClassOrInstance](../wiki/@ralphschuler.random.types.ClassOrInstance.type#classorinstance)

## Type Aliases

### ClassOrInstance

Ƭ **ClassOrInstance**\<`T`\>: `T` extends `object` ? `T` \| [`ConstructorFunction`](../wiki/@ralphschuler.random.types.ConstructorFunction.type#constructorfunction)\<`T`, [`ConstructorParametersOf`](../wiki/@ralphschuler.random.types.ConstructorParametersOf.type#constructorparametersof)\<[`ConstructorFunction`](../wiki/@ralphschuler.random.types.ConstructorFunction.type#constructorfunction)\<`T`\>\>\> : `never`

Type that can either be a class constructor or an instance of that class,
with constructor arguments automatically inferred.
Restricts to only allow class types.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[packages/random/src/types/ClassOrInstance.type.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/random/src/types/ClassOrInstance.type.ts#L9)
