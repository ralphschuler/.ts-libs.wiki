# Interface: AbortSignal

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AbortSignal

A signal object that allows you to communicate with a request and abort it if required
via its associated `AbortController` object.

**`Remarks`**

This interface is compatible with the `AbortSignal` interface defined in TypeScript's DOM types.
  It is redefined here, so it can be polyfilled without a DOM, for example with
  [abortcontroller-polyfill](https://www.npmjs.com/package/abortcontroller-polyfill) in a Node environment.

## Table of contents

### Properties

- [aborted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbortSignal#aborted-3)
- [reason](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbortSignal#reason-2)

### Methods

- [addEventListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbortSignal#addeventlistener-3)
- [removeEventListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbortSignal#removeeventlistener-3)

## Properties

### aborted

• `Readonly` **aborted**: `boolean`

Whether the request is aborted.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:18

___

### reason

• `Optional` `Readonly` **reason**: `any`

The abort reason.

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:22

## Methods

### addEventListener

▸ **addEventListener**(`type`, `listener`): `void`

Add an event listener to be triggered when this signal becomes aborted.

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | ``"abort"`` |
| `listener` | () => `void` |

#### Returns

`void`

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:26

___

### removeEventListener

▸ **removeEventListener**(`type`, `listener`): `void`

Remove an event listener that was previously added with [AbortSignal.addEventListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbortSignal#addeventlistener).

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | ``"abort"`` |
| `listener` | () => `void` |

#### Returns

`void`

#### Defined in

node_modules/formdata-node/node_modules/web-streams-polyfill/types/ponyfill.d.ts:30
