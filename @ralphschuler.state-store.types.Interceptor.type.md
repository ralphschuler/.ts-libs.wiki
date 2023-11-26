# Module: types/Interceptor.type

## Table of contents

### Type Aliases

- [Interceptor](../wiki/@ralphschuler.state-store.types.Interceptor.type#interceptor)

## Type Aliases

### Interceptor

Ƭ **Interceptor**\<`ValueType`\>: (`value`: `ValueType`) => `ValueType`

#### Type parameters

| Name | Description |
| :------ | :------ |
| `ValueType` | The type of value accepted by the interceptor. It serves as an input type for the interception function and also as its return type. |

#### Type declaration

▸ (`value`): `ValueType`

This type defines an interceptor function for modifying state values before they are stored.
An interceptor function accepts an initial state value and returns a potentially modified state value.
The function has a single parameter: `value` of generic type `ValueType`.
It is designed to modify `ValueType` values before they are set to the state.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `ValueType` | The initial state value which can be modified by the interceptor function. |

##### Returns

`ValueType`

Returns the potentially modified state value.

#### Defined in

[types/Interceptor.type.ts:11](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/types/Interceptor.type.ts#L11)
