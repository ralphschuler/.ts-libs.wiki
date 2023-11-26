# Class: OpenAIError

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).OpenAIError

## Hierarchy

- [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)

  ↳ **`OpenAIError`**

  ↳↳ [`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#constructor)

### Properties

- [cause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#cause)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#message)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#name)
- [stack](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#stack)
- [prepareStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#preparestacktrace)
- [stackTraceLimit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#capturestacktrace)

## Constructors

### constructor

• **new OpenAIError**(`message?`): [`OpenAIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |

#### Returns

[`OpenAIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError)

#### Inherited from

Error.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1081

• **new OpenAIError**(`message?`, `options?`): [`OpenAIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |
| `options?` | [`ErrorOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ErrorOptions) |

#### Returns

[`OpenAIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError)

#### Inherited from

Error.constructor

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:28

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

▪ `Static` `Optional` **prepareStackTrace**: (`err`: [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error), `stackTraces`: [`CallSite`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CallSite)[]) => `any`

#### Type declaration

▸ (`err`, `stackTraces`): `any`

Optional override for formatting stack traces

##### Parameters

| Name | Type |
| :------ | :------ |
| `err` | [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error) |
| `stackTraces` | [`CallSite`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CallSite)[] |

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
