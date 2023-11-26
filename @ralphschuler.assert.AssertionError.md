# Class: AssertionError

[@ralphschuler/assert](../wiki/@ralphschuler.assert).AssertionError

AssertionError

**`Param`**

## Hierarchy

- `Error`

  ↳ **`AssertionError`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.assert.AssertionError#constructor)

### Properties

- [cause](../wiki/@ralphschuler.assert.AssertionError#cause)
- [message](../wiki/@ralphschuler.assert.AssertionError#message)
- [name](../wiki/@ralphschuler.assert.AssertionError#name)
- [stack](../wiki/@ralphschuler.assert.AssertionError#stack)
- [prepareStackTrace](../wiki/@ralphschuler.assert.AssertionError#preparestacktrace)
- [stackTraceLimit](../wiki/@ralphschuler.assert.AssertionError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/@ralphschuler.assert.AssertionError#capturestacktrace)

## Constructors

### constructor

• **new AssertionError**(`message`): [`AssertionError`](../wiki/@ralphschuler.assert.AssertionError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

[`AssertionError`](../wiki/@ralphschuler.assert.AssertionError)

#### Overrides

Error.constructor

#### Defined in

[packages/assert/src/errors/AssertionError.error.ts:10](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/assert/src/errors/AssertionError.error.ts#L10)

## Properties

### cause

• `Optional` **cause**: `unknown`

#### Inherited from

Error.cause

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:24

___

### message

• **message**: `string`

#### Inherited from

Error.message

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1076

___

### name

• **name**: `string`

#### Inherited from

Error.name

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1075

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

Error.stack

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1077

___

### prepareStackTrace

▪ `Static` `Optional` **prepareStackTrace**: (`err`: `Error`, `stackTraces`: `CallSite`[]) => `any`

#### Type declaration

▸ (`err`, `stackTraces`): `any`

Optional override for formatting stack traces

##### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `Error` |
| `stackTraces` | `CallSite`[] |

##### Returns

`any`

**`See`**

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Inherited from

Error.prepareStackTrace

#### Defined in

node_modules/@types/node/globals.d.ts:11

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

Error.stackTraceLimit

#### Defined in

node_modules/@types/node/globals.d.ts:13

## Methods

### captureStackTrace

▸ **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Create .stack property on a target object

#### Parameters

| Name | Type |
| :------ | :------ |
| `targetObject` | `object` |
| `constructorOpt?` | `Function` |

#### Returns

`void`

#### Inherited from

Error.captureStackTrace

#### Defined in

node_modules/@types/node/globals.d.ts:4
