# Class: StateStore\<StateType\>

[@ralphschuler/state-store](../wiki/@ralphschuler.state-store).[StateStore](../wiki/@ralphschuler.state-store.StateStore).StateStore

Class responsible for managing application state and notifying listeners about changes.
Utilizes Proxy for intercepting state property assignments.

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `StateType` | extends [`StateProperties`](../wiki/@ralphschuler.state-store.types.StateProperties.type#stateproperties) | The type of the state this store will manage. |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.state-store.StateStore.StateStore#constructor)

### Properties

- [interceptors](../wiki/@ralphschuler.state-store.StateStore.StateStore#interceptors)
- [listeners](../wiki/@ralphschuler.state-store.StateStore.StateStore#listeners)
- [middlewares](../wiki/@ralphschuler.state-store.StateStore.StateStore#middlewares)
- [state](../wiki/@ralphschuler.state-store.StateStore.StateStore#state)

### Methods

- [applyInterceptors](../wiki/@ralphschuler.state-store.StateStore.StateStore#applyinterceptors)
- [applyMiddlewares](../wiki/@ralphschuler.state-store.StateStore.StateStore#applymiddlewares)
- [createProxy](../wiki/@ralphschuler.state-store.StateStore.StateStore#createproxy)
- [notifyListeners](../wiki/@ralphschuler.state-store.StateStore.StateStore#notifylisteners)
- [updateState](../wiki/@ralphschuler.state-store.StateStore.StateStore#updatestate)

## Constructors

### constructor

• **new StateStore**\<`StateType`\>(`state`): [`StateStore`](../wiki/@ralphschuler.state-store.StateStore.StateStore)\<`StateType`\>

Initializes a new StateStore instance.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `StateType` | extends [`StateProperties`](../wiki/@ralphschuler.state-store.types.StateProperties.type#stateproperties) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | `StateType` | The initial state of the store. |

#### Returns

[`StateStore`](../wiki/@ralphschuler.state-store.StateStore.StateStore)\<`StateType`\>

#### Defined in

[StateStore.ts:22](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L22)

## Properties

### interceptors

• `Protected` **interceptors**: [`Interceptors`](../wiki/@ralphschuler.state-store.types.Interceptors.type#interceptors)\<`StateType`\> = `{}`

#### Defined in

[StateStore.ts:16](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L16)

___

### listeners

• `Protected` **listeners**: [`Listeners`](../wiki/@ralphschuler.state-store.types.Listeners.type#listeners)\<`StateType`\> = `{}`

#### Defined in

[StateStore.ts:14](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L14)

___

### middlewares

• `Protected` **middlewares**: [`Middlewares`](../wiki/@ralphschuler.state-store.types.Middlewares.type#middlewares)\<`StateType`\> = `{}`

#### Defined in

[StateStore.ts:15](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L15)

___

### state

• `Protected` **state**: `StateType`

#### Defined in

[StateStore.ts:13](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L13)

## Methods

### applyInterceptors

▸ **applyInterceptors**\<`PropertyKey`\>(`property`, `value`): `StateType`[`PropertyKey`]

Applies interceptors for a given property.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `PropertyKey` | extends `string` \| `number` \| `symbol` | The key of the property for which interceptors are to be applied. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `property` | `PropertyKey` | The property for which interceptors should be applied. |
| `value` | `StateType`[`PropertyKey`] | The value to be passed through interceptors. |

#### Returns

`StateType`[`PropertyKey`]

The value after passing through all interceptors.

#### Defined in

[StateStore.ts:78](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L78)

___

### applyMiddlewares

▸ **applyMiddlewares**\<`PropertyKey`\>(`property`, `value`, `next`): `void`

Applies middlewares for a given property.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `PropertyKey` | extends `string` \| `number` \| `symbol` | The key of the property for which middlewares are to be applied. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `property` | `PropertyKey` | The property for which middlewares should be applied. |
| `value` | `StateType`[`PropertyKey`] | The value to be passed through middlewares. |
| `next` | () => `void` | The callback to invoke after all middlewares have been applied. |

#### Returns

`void`

#### Defined in

[StateStore.ts:97](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L97)

___

### createProxy

▸ **createProxy**(): [`StateStore`](../wiki/@ralphschuler.state-store.StateStore.StateStore)\<`StateType`\>

Creates a proxy to handle get and set operations transparently.

#### Returns

[`StateStore`](../wiki/@ralphschuler.state-store.StateStore.StateStore)\<`StateType`\>

A proxy wrapped instance of the StateStore.

#### Defined in

[StateStore.ts:31](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L31)

___

### notifyListeners

▸ **notifyListeners**\<`PropertyKey`\>(`property`, `value`): `void`

Notifies all listeners about a change in state for a given property.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `PropertyKey` | extends `string` \| `number` \| `symbol` | The key of the property for which listeners are to be notified. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `property` | `PropertyKey` | The property that has changed. |
| `value` | `StateType`[`PropertyKey`] | The new value of the property. |

#### Returns

`void`

#### Defined in

[StateStore.ts:125](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L125)

___

### updateState

▸ **updateState**\<`PropertyKey`\>(`property`, `value`): `void`

Updates the state for a given property and notifies the relevant listeners.
Applies interceptors and middlewares before updating the state.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `PropertyKey` | extends `string` \| `number` \| `symbol` | The key of the property to be updated. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `property` | `PropertyKey` | The property to update. |
| `value` | `StateType`[`PropertyKey`] | The new value for the property. |

#### Returns

`void`

#### Defined in

[StateStore.ts:60](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/state-store/src/StateStore.ts#L60)
