# Class: NormalizedError

[@ralphschuler/ts-error](../wiki/@ralphschuler.ts-error).NormalizedError

## Hierarchy

- `Error`

  ↳ **`NormalizedError`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ts-error.NormalizedError#constructor)

### Properties

- [cause](../wiki/@ralphschuler.ts-error.NormalizedError#cause)
- [environment](../wiki/@ralphschuler.ts-error.NormalizedError#environment)
- [message](../wiki/@ralphschuler.ts-error.NormalizedError#message)
- [name](../wiki/@ralphschuler.ts-error.NormalizedError#name)
- [originalValue](../wiki/@ralphschuler.ts-error.NormalizedError#originalvalue)
- [stack](../wiki/@ralphschuler.ts-error.NormalizedError#stack)
- [timestamp](../wiki/@ralphschuler.ts-error.NormalizedError#timestamp)
- [prepareStackTrace](../wiki/@ralphschuler.ts-error.NormalizedError#preparestacktrace)
- [stackTraceLimit](../wiki/@ralphschuler.ts-error.NormalizedError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/@ralphschuler.ts-error.NormalizedError#capturestacktrace)

## Constructors

### constructor

• **new NormalizedError**(`error`, `originalValue?`): [`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `Error` |
| `originalValue?` | `unknown` |

#### Returns

[`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError)

#### Overrides

Error.constructor

#### Defined in

[packages/ts-error/src/errors/NormalizedError.error.ts:6](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/errors/NormalizedError.error.ts#L6)

## Properties

### cause

• `Optional` **cause**: `unknown`

#### Inherited from

Error.cause

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:24

___

### environment

• **environment**: `string`

#### Defined in

[packages/ts-error/src/errors/NormalizedError.error.ts:4](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/errors/NormalizedError.error.ts#L4)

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

### originalValue

• **originalValue**: `unknown`

#### Defined in

[packages/ts-error/src/errors/NormalizedError.error.ts:2](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/errors/NormalizedError.error.ts#L2)

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

Error.stack

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1077

___

### timestamp

• **timestamp**: `string`

#### Defined in

[packages/ts-error/src/errors/NormalizedError.error.ts:3](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/errors/NormalizedError.error.ts#L3)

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
