# Interface: AbortController

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AbortController

A controller object that allows you to abort one or more DOM requests as and when desired.

## Table of contents

### Properties

- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbortController#signal)

### Methods

- [abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbortController#abort)

## Properties

### signal

• `Readonly` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

Returns the AbortSignal object associated with this object.

#### Defined in

node_modules/@types/node/globals.d.ts:52

## Methods

### abort

▸ **abort**(`reason?`): `void`

Invoking this method will set this object's AbortSignal's aborted flag and signal to any observers that the associated activity is to be aborted.

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `any` |

#### Returns

`void`

#### Defined in

node_modules/@types/node/globals.d.ts:56
