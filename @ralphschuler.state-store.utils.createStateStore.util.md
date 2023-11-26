# Module: utils/createStateStore.util

## Table of contents

### Functions

- [createStateStore](../wiki/@ralphschuler.state-store.utils.createStateStore.util#createstatestore)

## Functions

### createStateStore

▸ **createStateStore**\<`StateType`\>(`state`): [`StateStore`](../wiki/@ralphschuler.state-store.StateStore.StateStore)\<`StateType`\>

Factory function for creating a new StateStore.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `StateType` | extends [`StateProperties`](../wiki/@ralphschuler.state-store.types.StateProperties.type#stateproperties) | The type of the state to be managed by the store. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | `StateType` | Initial state of the store. |

#### Returns

[`StateStore`](../wiki/@ralphschuler.state-store.StateStore.StateStore)\<`StateType`\>

A new StateStore instance.

#### Defined in

[utils/createStateStore.util.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/utils/createStateStore.util.ts#L9)
