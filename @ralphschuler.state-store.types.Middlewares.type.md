# Module: types/Middlewares.type

## Table of contents

### Type Aliases

- [Middlewares](../wiki/@ralphschuler.state-store.types.Middlewares.type#middlewares)

## Type Aliases

### Middlewares

Ƭ **Middlewares**\<`StateType`\>: \{ [Property in keyof StateType]?: Middleware\<StateType[Property]\>[] }

Type definition for middlewares. Keyed by state property names.

#### Type parameters

| Name |
| :------ |
| `StateType` |

#### Defined in

[types/Middlewares.type.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/types/Middlewares.type.ts#L6)
