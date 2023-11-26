# Module: types/Interceptors.type

## Table of contents

### Type Aliases

- [Interceptors](../wiki/@ralphschuler.state-store.types.Interceptors.type#interceptors)

## Type Aliases

### Interceptors

Ƭ **Interceptors**\<`StateType`\>: \{ [Property in keyof StateType]?: Interceptor\<StateType[Property]\>[] }

This type defines a structure for storing multiple interceptors based on state property names.
The `Interceptors` type is an object where each key is a property name from the `StateType` and the value is an optional array of `Interceptor` functions.
It is particularly useful in scenarios where you want to apply one or more interceptors to different properties of your state.

#### Type parameters

| Name | Description |
| :------ | :------ |
| `StateType` | This is the state type whose keys are used to associate interceptors. |

#### Defined in

[types/Interceptors.type.ts:12](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/types/Interceptors.type.ts#L12)
