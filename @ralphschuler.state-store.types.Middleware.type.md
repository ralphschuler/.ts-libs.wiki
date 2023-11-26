# Module: types/Middleware.type

## Table of contents

### Type Aliases

- [Middleware](../wiki/@ralphschuler.state-store.types.Middleware.type#middleware)

## Type Aliases

### Middleware

Ƭ **Middleware**\<`ValueType`\>: (`value`: `ValueType`, `next`: () => `void`) => `void`

#### Type parameters

| Name | Description |
| :------ | :------ |
| `ValueType` | The type of value the middleware accepts. |

#### Type declaration

▸ (`value`, `next`): `void`

Middleware function for state transformations.

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `ValueType` |
| `next` | () => `void` |

##### Returns

`void`

#### Defined in

[types/Middleware.type.ts:5](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/types/Middleware.type.ts#L5)
