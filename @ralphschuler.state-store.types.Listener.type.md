# Module: types/Listener.type

## Table of contents

### Type Aliases

- [Listener](../wiki/@ralphschuler.state-store.types.Listener.type#listener)

## Type Aliases

### Listener

Ƭ **Listener**\<`ValueType`\>: (`value`: `ValueType`) => `void`

#### Type parameters

| Name | Description |
| :------ | :------ |
| `ValueType` | The type of value the listener accepts. |

#### Type declaration

▸ (`value`): `void`

A function that gets called when a state property is updated.

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `ValueType` |

##### Returns

`void`

#### Defined in

[types/Listener.type.ts:5](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/types/Listener.type.ts#L5)
