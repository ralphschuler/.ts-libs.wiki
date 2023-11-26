# Module: types/Listeners.type

## Table of contents

### Type Aliases

- [Listeners](../wiki/@ralphschuler.state-store.types.Listeners.type#listeners)

## Type Aliases

### Listeners

Ƭ **Listeners**\<`StateType`\>: \{ [Property in keyof StateType]?: Listener\<StateType[Property]\>[] }

Type definition for listeners. Keyed by state property names.

#### Type parameters

| Name |
| :------ |
| `StateType` |

#### Defined in

[types/Listeners.type.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/types/Listeners.type.ts#L6)
